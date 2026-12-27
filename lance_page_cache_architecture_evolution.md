# Lance Page 缓存架构演进详解（v0 → v4）

本文以一个固定的 Lance 文件读取案例贯穿始终，先给出全部核心结构体的真实字段定义，再按 **v0 → v1 → v2 → v3（现状）→ v4（P0 优化）** 五个阶段逐步推演这套缓存架构是如何形成、为何出现 2× 双倍计重以及如何彻底解决的。

---

## 一、贯穿全文的固定案例

- **文件与列**：`data.lance`，第 0 列（`column_index = 0`）为字符串列，按 Page 存储。
- **目标页**：第 3 页（`page_index = 3`，覆盖行号 `3000..4000`），采用 **MiniBlock** 编码。
  - **页级初始化数据** `MiniBlockCacheableState`（chunk 偏移索引 + 字典）：从磁盘读取并解码后占 **1 MiB**。
  - **页调度器壳子** `PageInfoAndScheduler`（内含 `MiniBlockScheduler` 配置字段）：占 **500 B**。
- **全局缓存**：进程内 `Session.metadata_cache`（`LanceCache`），容量上限 **1 GiB**，按每条 entry 的字节权重（`key_footprint + value.deep_size_of()`）做 LRU 淘汰。
- **业务请求**：连续点查第 3 页中的不同行：`读第 3005 行` → `读第 3010 行` → `读第 3020 行`（既可能复用同一个 `FileReader`，也可能重新打开新的 `FileReader`）。

---

## 二、核心结构体与字段定义

先通过全景图看清各结构体之间的归属关系（实线表示强持有 / `Arc` / `Box`，虚线表示弱引用 `Weak`）：

```mermaid
flowchart TD
    subgraph Reader["单次/长驻文件读取器 (每个 FileReader 独立一份)"]
        FR["FileReader\n(metadata: Arc of CachedFileMetadata)"]
        DE["DecodeEngine\n(path, scheduler, cache)"]
        POOL["PageSchedulerPool\n(columns: Map of PoolKey -> Weak)"]
        SCP["SharedColumnPages\n(pages: Weak(PageInfoAndScheduler) 数组)"]

        FR -- "core" --> DE
        DE -- "page_pool (Arc)" --> POOL
        POOL -. "columns (Weak)" .-> SCP
    end

    subgraph GlobalCache["全局 Session.metadata_cache (LanceCache, 进程内跨 FileReader 共享)"]
        E1["Entry 1: PageDataCacheKey\n→ CachedPage"]
        E2["Entry 2: PooledPageSchedulerCacheKey\n→ CachedPageScheduler"]
    end

    subgraph PageObjects["第 3 页在堆上的实际对象"]
        PIS["PageInfoAndScheduler (500 B)\n(page_index=3, row_range=3000..4000)"]
        MBS["MiniBlockScheduler\n(解压器与文件偏移配置)"]
        DATA["MiniBlockCacheableState (1 MiB)\n(实现 CachedPageData: chunk_index + dictionary)"]

        PIS -- "scheduler (Box)" --> MBS
        MBS -- "page_meta\n(v3: Arc / v4: Weak)" --> DATA
    end

    PIN["PinnedPages (单次读取局部变量)\nVec(Arc of dyn Any)"]

    DE -- "cache (Arc)" --> GlobalCache
    SCP -. "pages[3] (Weak, O(1) 热读)" .-> PIS
    E2 -- "page (Arc, 托管保活)" --> PIS
    E1 -- "data (Arc, 跨 Reader 复用)" --> DATA
    PIN -- "在途读取期间临时 pin (Arc)" --> PIS
    PIN -. "v4 同步 pin (Arc)" .-> DATA
```

- **纵向看归属**：`FileReader` → `DecodeEngine` → `PageSchedulerPool` → `SharedColumnPages` 是**某个打开的文件句柄私有**的调度链；`Session.metadata_cache` 是**全局共享**的缓存池。
- **横向看引用**：`SharedColumnPages` 只用 `Weak` 指向 `PageInfoAndScheduler`，真正的长期强引用托管在 `metadata_cache` 的 Entry 2（`PooledPageSchedulerCacheKey`）里；而最重的 `MiniBlockCacheableState`（1 MiB）由 Entry 1（`PageDataCacheKey`）强持有以支持跨 `FileReader` 复用；`PinnedPages` 仅在一次读请求执行期间临时强持有，读完立即释放。

### 1. 文件读取器：`FileReader` 与 `DecodeEngine`

`FileReader`（[reader.rs](file:///Users/wuzilong/AI/lance/rust/lance-file/src/reader.rs#L632-L635)，及其按列裁剪变体 `ProjectedFileReader`）是 Lance 用来**打开并读取单个 `.lance` 文件**（数据 fragment 文件 `data.lance`，或索引文件 `invert.lance` / `docs.lance` / `tokens.lance`）的读取器句柄：

```rust
pub struct FileReader {
    pub(crate) core: DecodeEngine,
    pub(crate) metadata: Arc<CachedFileMetadata>, // schema、列元数据、页偏移信息
}

pub(crate) struct DecodeEngine {
    path: Arc<Path>,                                // 文件路径（用作 metadata_cache 命名空间前缀）
    pub scheduler: Arc<dyn EncodingsIo>,            // 底层字节范围 I/O 调度器
    pub base_projection: ReaderProjection,
    pub metadata_provider: FileMetadataProvider,
    pub read_projection: Arc<dyn ReadProjection>,
    pub decoder_plugins: Arc<DecoderPlugins>,
    pub cache: Arc<LanceCache>,                     // 指向全局 Session.metadata_cache
    pub options: FileReaderOptions,
    /// 归属当前 FileReader 实例的页调度器池（跨本 reader 的所有读取复用）
    page_pool: Arc<StructuralPageSchedulerPool>,
    base_plan: Arc<OnceLock<Arc<CachedProjectionPlan>>>,
    projection_plans: Arc<RwLock<Vec<Arc<CachedProjectionPlan>>>>,
    v20_codec_pool_budget: Option<u64>,
    pub(crate) admitted_flat_scope: Option<Arc<AdmittedFlatReadScope>>,
}
```

#### 为什么读同一页也可能是不同的 `FileReader`？

`FileReader` **不是全进程单例**，生命周期通常绑定在单次读取任务或某个索引句柄上。以下 4 种常见场景都会对同一个 `data.lance` 创建新的 `FileReader` 实例（每个实例都有自己全新且初始为空的 `page_pool`）：

1. **先后两次独立查询**：第 1 次 `dataset.take(&[3005])` 打开 `data.lance` 生成 `FileReader_A`，读完第 3 页后被 drop；第 2 次 `dataset.take(&[3010])` 重新打开 `data.lance`，生成全新的 `FileReader_B`。
2. **并发的多条查询**：查询 1（读第 `3005` 行）和查询 2（读第 `3010` 行）同时执行 `open_file("data.lance")`，内存中同时存在 `FileReader_1` 和 `FileReader_2`。
3. **不同投影或读取选项**：一条查询只读 `id` 列，另一条读 `id, text` 两列，或挂了不同的 `IoStatsRecorder` / `FileReaderOptions`，各自持有不同的 `FileReader` / `ProjectedFileReader`。
4. **不同 `Dataset` 版本读同一个不可变旧文件**：表追加写入新版本后，旧 fragment 文件 `data.lance` 不可变；新版本 `Dataset` 打开它时会创建新 `FileReader`，但仍共享同一个 `Session.metadata_cache`。

正因如此，缓存分为两层复用：
- **同一 `FileReader` 内重复读第 3 页**：走本 `FileReader.core.page_pool` 里的 `SharedColumnPages.pages[3]`（`Weak::upgrade()`），O(1) 复用，不查 `metadata_cache`。
- **不同 `FileReader` 读同一 `data.lance` 第 3 页**：新 `FileReader` 的 `page_pool` 为空，但按文件路径前缀查全局 `Session.metadata_cache` 的 `PageDataCacheKey` 可直接命中已解码的 `Arc<MiniBlockCacheableState>`（1 MiB），省掉重复磁盘/S3 I/O 与反序列化。

---

### 2. 页级初始化数据：`MiniBlockCacheableState`（实现 `CachedPageData`）

位于 [scheduler.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/scheduler.rs#L155-L177)，是该页**最重的数据**（本例 **1 MiB**）：

```rust
pub(super) struct MiniBlockCacheableState {
    /// 每个 chunk 在文件中的字节范围与行/元素映射索引
    pub(super) chunk_index: MiniBlockChunkIndex,
    /// 该页的字典编码数据块（若有）
    pub(super) dictionary: Option<Arc<DataBlock>>,
}
```

Lance 中所有需要页级初始化数据的编码都实现统一 trait `CachedPageData: Any + Send + Sync + DeepSizeOf + 'static`（[primitive.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive.rs#L323)）：

| 编码布局 | `CachedPageData` 实现结构体 | 核心载荷字段 | 源码位置 |
| --- | --- | --- | --- |
| MiniBlock | `MiniBlockCacheableState` | `chunk_index`, `dictionary` | [scheduler.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/scheduler.rs#L155-L160) |
| FullZip | `FullZipCacheableState` | `rep_index_buffer: LanceBuffer`, `validated: AtomicBool` | [fullzip_decode.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs#L1394-L1399) |
| Constant | `CachedConstantState` | `scalar: ArrayRef`, `rep`, `def` | [constant.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/constant.rs#L82-L86) |
| Blob | `BlobCacheableState` | `positions: Arc<UInt64Array>`, `sizes: Arc<UInt64Array>` | [blob.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/blob.rs#L229-L232) |
| ComplexAllNull | `CachedComplexAllNullState` | `rep: Option<LazyLevels>`, `def: Option<LazyLevels>` | [all_null.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/all_null.rs#L689-L692) |
| Sparse Dictionary | `CachedDictionary` | `indices: Arc<[u32]>`, `items: Arc<dyn CachedPageData>` | [dictionary.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/sparse/dictionary.rs#L118-L121) |
| Planar Sparse | `CachedPlanarSparse` | `plan`, `positions`, `values: Option<Arc<dyn CachedPageData>>` | [planar.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/sparse/planar.rs#L1182-L1186) |

---

### 3. 页调度器：`MiniBlockScheduler` 与 `PageInfoAndScheduler`

#### `MiniBlockScheduler`（[scheduler.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/scheduler.rs#L206-L225)）

壳子本身仅含从文件 footer/protobuf 解析出的轻量配置（本例 **~500 B**）：

```rust
pub struct MiniBlockScheduler {
    pub(super) allow_sharding: bool,
    pub(in super::super) structural_projection: Option<StructuralProjection>,
    pub(super) structural_cache: Option<WeakLanceCache>,

    // 以下字段全部来自文件元数据 protobuf，不涉及数据区 I/O
    pub(in super::super) buffers: MiniBlockBuffers, // chunk_metadata/chunk_data/dictionary/repetition_index 的 (offset, size)
    pub(super) priority: u64,
    pub(super) items_in_page: u64,
    pub(super) repetition_index: Option<RepetitionIndex>,
    pub(super) num_buffers: u64,
    pub(super) rep_decompressor: Option<Arc<dyn BlockDecompressor>>,
    pub(super) def_decompressor: Option<Arc<dyn BlockDecompressor>>,
    pub(super) value_decompressor: Arc<dyn MiniBlockDecompressor>,
    pub(super) def_meaning: Arc<[DefinitionInterpretation]>,
    pub(super) dictionary: Option<MiniBlockSchedulerDictionary>,

    // 初始化后填充：指向该页的 MiniBlockCacheableState
    // - v3（现状）: Option<Arc<MiniBlockCacheableState>>   <-- 强引用，导致双倍计重根源
    // - v4（P0）  : Option<Weak<MiniBlockCacheableState>>  <-- 弱引用，解除强持有
    pub(super) page_meta: Option<Weak<MiniBlockCacheableState>>,
    pub(super) has_large_chunk: bool,
}
```

#### `PageInfoAndScheduler`（[field.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/field.rs#L201-L205)）

在列级调度器中对单页调度器的封装：

```rust
struct PageInfoAndScheduler {
    page_index: usize,                          // 本例为 3
    row_range: Range<u64>,                      // 本例为 3000..4000
    scheduler: Box<dyn StructuralPageScheduler>,// 本例为 Box<MiniBlockScheduler>
    // v4 新增：弱引用指向该页关联的 CachedPageData，用于在热读 upgrade 时同步 pin 到 PinnedPages
    // cached_data: Option<Weak<dyn Any + Send + Sync>>,
}
```

---

### 4. `metadata_cache` 中的两条 Cache Entry

#### Entry 1：`PageDataCacheKey` → `CachedPage`（[primitive.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive.rs#L382-L428)）

面向**跨 `FileReader` 复用**的可移植页数据缓存：

```rust
pub struct PageDataCacheKey {
    pub column_index: u32,             // 本例为 0
    pub page_index: u32,               // 本例为 3
    pub view: PageCacheView,           // Native / BlobDescriptor / BlobPayload
    pub target_data_type_tag: Arc<str>,// 目标 Arrow 类型标签，避免不同解码视图碰撞
}

pub struct CachedPage {
    data: Arc<dyn CachedPageData>,     // 本例为 Arc<MiniBlockCacheableState>（1 MiB）
}
```

#### Entry 2：`PooledPageSchedulerCacheKey` → `CachedPageScheduler`（[field.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/field.rs#L224-L246)）

面向**同一 `FileReader` 内部保活**的托管槽位（代码中只 `insert`，不 `get`）：

```rust
struct PooledPageSchedulerCacheKey {
    column_index: u32,                  // 本例为 0
    page_index: u32,                    // 本例为 3
    cache_repetition_index: bool,       // FullZip 是否缓存 repetition index
    cache_value_tiles: bool,            // Blob v2 是否缓存 value tiles
    list_read_mode: Option<ListReadMode>,
    target_data_type_hash: u64,
}

struct CachedPageScheduler {
    page: Arc<PageInfoAndScheduler>,    // 持有该页调度器的唯一长期强引用
    deep_size_bytes: usize,             // 申报给 metadata_cache 的驱逐权重
}
```

---

### 5. `FileReader` 内部的池化索引与单次读保活容器

#### `PageSchedulerPool` 与 `SharedColumnPages`（[field.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/field.rs#L310-L323) & [field.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/field.rs#L604-L610)）

```rust
pub struct PageSchedulerPool {
    /// 绑定当前文件命名空间的 LanceCache（底层指向 Session.metadata_cache）
    cache: Arc<LanceCache>,
    /// (column_index, target_type, list_mode, ...) -> Weak<SharedColumnPages>
    columns: RwLock<HashMap<PageSchedulerPoolKey, Weak<SharedColumnPages>>>,
    next_prune_at: AtomicUsize,
}

struct SharedColumnPages {
    page_row_ends: Arc<[u64]>,                       // 每页结束行号，用于二分定位行所属页
    pages: Box<[RwLock<Weak<PageInfoAndScheduler>>]>,// 按 page_index 索引的弱引用数组（O(1) 直达）
    init_lock: tokio::sync::Mutex<bool>,             // 串行化该列冷页初始化，同时记录是否已做过预取
    cache: Arc<LanceCache>,                          // 与 PageSchedulerPool 相同的 metadata_cache 子命名空间
    page_source: PageSchedulerSource,                // 冷启动构建 PageInfoAndScheduler 所需的列元信息
    column_index: u32,
    target_data_type_tag: Arc<str>,
    target_data_type_hash: u64,
}
```

#### `PinnedPages`（[decoder.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/decoder.rs#L5244)）

单次读请求的局部保活列表，生命周期严格绑定在一次 `initialize_and_pin → schedule_ranges` 期间：

```rust
pub(crate) type PinnedPages = Vec<Arc<dyn Any + Send + Sync>>;
```

---

## 三、架构五代演进推演（v0 → v4）

### v0：无缓存（最朴素实现）

#### 执行流程（读第 `3005` 行 → `3010` 行 → `3020` 行）
1. 每次查询现场创建 `PageInfoAndScheduler`（内含 `MiniBlockScheduler`，500 B）。
2. 调用 `init_layout()` 得到第 3 页元数据区间，发一次磁盘/S3 I/O 读回字节流。
3. 调用 `init_from_buffers()` 解码出 `MiniBlockCacheableState`（1 MiB）。
4. 在 `chunk_index` 里查出目标行所在 chunk 偏移，发数据区 I/O 读取并解码返回。
5. 请求结束，所有对象 drop。

#### 暴露的问题
连续读第 `3005`、`3010`、`3020` 行时，每次都重复发 I/O 读取同一份 1 MiB 的 chunk 索引与字典并重复反序列化，延迟与 IOPS 过高。

---

### v1：引入 `PageDataCacheKey` 缓存解码后的页数据

#### 演进目标
消除跨请求的重复元数据 I/O 和反序列化开销，并支持**跨 `FileReader` 复用**。

#### 执行流程
1. **读第 `3005` 行**：
   - 创建 `PageInfoAndScheduler`（500 B）。
   - 用 `PageDataCacheKey { col: 0, page: 3, view: Native, ... }` 查 `metadata_cache` → Miss。
   - 读盘解码出 `Arc<MiniBlockCacheableState>`（1 MiB），写入 `metadata_cache`（**记账 +1 MiB**）。
   - 调用 `scheduler.try_load(&data)` 后执行调度；读完 `PageInfoAndScheduler` drop，`metadata_cache` 保留 `Arc<MiniBlockCacheableState>`（强引用计数 = 1）。
2. **读第 `3010` 行（即使重新打开了新的 `FileReader`）**：
   - 重新创建 `PageInfoAndScheduler`（500 B）。
   - 查 `PageDataCacheKey` → **Hit**，直接拿到同一份 `Arc<MiniBlockCacheableState>`，0 次元数据 I/O。

#### 新暴露的问题
同一个 `FileReader` 高频点查第 3 页时，每次读取依然需要：
1. 反复构造 `PageInfoAndScheduler` / `MiniBlockScheduler`（重建解压器、分配 `Box`）；
2. 每次都要构造 `PageDataCacheKey`、算哈希、访问全局 `metadata_cache` 的分片锁并执行 `downcast`。

---

### v2：在 `FileReader` 内增加按页号索引的强引用数组

#### 演进目标
同一个 `FileReader` 连续热读时，跳过调度器重建和 `metadata_cache` 查找。

#### 做法
在 `SharedColumnPages` 中维护 `pages: Box<[Option<Arc<PageInfoAndScheduler>>]>`：
- 读第 `3005` 行：初始化完 `Arc<PageInfoAndScheduler>`（其内部 `MiniBlockScheduler.page_meta` 强持有 `Arc<MiniBlockCacheableState>`）后直接存入 `pages[3]`。
- 读第 `3010`、`3020` 行：直接按数组下标 `pages[3]` 取出就绪调度器，**O(1)、无哈希、无缓存锁**。

#### 新暴露的问题（内存失控 / OOM）
如果 `data.lance` 有 **5,000 页**（每页 1 MiB），`FileReader` 长期存活并扫过全表：
- `pages[0..5000]` 直接强持有 5,000 个 `Arc<PageInfoAndScheduler>`，每个又强持有 1 MiB 的 `MiniBlockCacheableState` → **直接钉死 5 GiB 物理内存**；
- 即使 `metadata_cache`（上限 1 GiB）触发 LRU 把全部 `PageDataCacheKey` 都淘汰掉，因为 `SharedColumnPages.pages` 仍然拿着强引用，物理内存 **1 字节都无法释放**。

---

### v3（Lance 现状）：`SharedColumnPages` 改存 `Weak` + `PooledPageSchedulerCacheKey` 托管强引用

#### 演进目标
同时保留 v2 的 `pages[3]` O(1) 热读速度，并让 `PageInfoAndScheduler` 受 `metadata_cache`（1 GiB 上限 + LRU）淘汰管控。

#### 做法
1. `SharedColumnPages.pages[3]` 改为 **`Weak<PageInfoAndScheduler>`**（不拥有强引用，不阻止回收）。
2. 把唯一的长期强引用 `Arc<PageInfoAndScheduler>` 存入 `metadata_cache`，key 为 **`PooledPageSchedulerCacheKey`**（代码中只 `insert`、从不 `get`）。
3. **热读第 `3010` 行**：直接执行 `pages[3].read().upgrade()` → 只要 `metadata_cache` 未淘汰 `PooledPageSchedulerCacheKey`，强引用计数 ≥ 1，`upgrade()` 立即成功，全程不碰 `metadata_cache`。
4. **缓存满淘汰**：`metadata_cache` 驱逐 `PooledPageSchedulerCacheKey` → `Arc<PageInfoAndScheduler>` 强引用计数降为 0 → 自动 drop；下次 `pages[3].upgrade()` 返回 `None` 再走 miss 路径重建。

#### v3 的记账两难 → 产生 2× 双倍计重 Bug

```mermaid
flowchart LR
    subgraph Cache["Session.metadata_cache (上限 1 GiB)"]
        E1["Entry 1: PageDataCacheKey\nCachedPage\n记账: 1 MiB"]
        E2["Entry 2: PooledPageSchedulerCacheKey\nCachedPageScheduler\n记账: 500 B + 1 MiB (重复!)"]
    end

    SC["SharedColumnPages.pages[3]\nWeak(PageInfoAndScheduler)"]
    P["PageInfoAndScheduler (500 B)\nMiniBlockScheduler.page_meta"]
    D["MiniBlockCacheableState\n堆上唯一物理内存: 1 MiB"]

    SC -. "Weak (O(1) 热读)" .-> P
    E2 -- "Arc (强引用)" --> P
    P -- "Arc (强引用)" --> D
    E1 -- "Arc (强引用)" --> D
```

在 v3 中，第 3 页在 `metadata_cache` 里同时存在两个条目，且都强引用了同一份 `MiniBlockCacheableState`：
- **如果 Entry 2 只记账 500 B（不加 1 MiB）**：一旦 `metadata_cache` 满并先淘汰了 Entry 1（`PageDataCacheKey`），缓存认为释放了 1 MiB，但 Entry 2 中的 `MiniBlockScheduler.page_meta` 仍强持有这份 1 MiB → **物理内存未释放、缓存却少算 1 MiB（欠计导致 OOM）**。
- **为了防止欠计**：代码在 [field.rs](file:///Users/wuzilong/AI/lance/rust/lance-encoding/src/encodings/logical/primitive/field.rs#L554-L556) 给 Entry 2 也加上了 `.saturating_add(cached_size_bytes)`：
  ```rust
  let deep_size_bytes = std::mem::size_of::<PageInfoAndScheduler>()
      .saturating_add(page.scheduler.estimated_size_bytes())
      .saturating_add(cached_size_bytes); // 再次计入 1 MiB
  ```
- **最终结果**：第 3 页堆上只占 **1 MiB + 500 B**，但在 `metadata_cache` 中被扣掉了 **2 MiB + 500 B**（有效缓存容量减半）。

---

### v4（P0 优化方案）：调度器改持 `Weak` + 单次读期间由 `PinnedPages` 临时强持有

#### 演进目标
打破 v3 的两难：让 `PageDataCacheKey` 成为 `MiniBlockCacheableState` 的**唯一长期强持有者和唯一计重方**，从而既能安全移除 Entry 2 上重复的 `+ 1 MiB`，又能保证 Entry 1 被淘汰时物理内存立即释放。

```mermaid
flowchart LR
    subgraph Cache["Session.metadata_cache (上限 1 GiB)"]
        E1["Entry 1: PageDataCacheKey\nCachedPage\n唯一记账: 1 MiB"]
        E2["Entry 2: PooledPageSchedulerCacheKey\nCachedPageScheduler\n仅记账壳子: 500 B"]
    end

    SC["SharedColumnPages.pages[3]\nWeak(PageInfoAndScheduler)"]
    P["PageInfoAndScheduler (500 B)\ncached_data: Weak\nMiniBlockScheduler.page_meta: Weak"]
    D["MiniBlockCacheableState\n堆上唯一物理内存: 1 MiB"]
    PIN["单次读局部变量 PinnedPages\n(仅调度期间临时强持有 page + data)"]

    SC -. "Weak" .-> P
    E2 -- "Arc (强引用)" --> P
    P -. "Weak (不阻止回收)" .-> D
    E1 -- "Arc (唯一长期强引用)" --> D
    PIN -- "临时 Arc" --> P
    PIN -- "临时 Arc" --> D
```

#### 用固定例子走一遍 v4 的完整执行与引用计数变化

1. **首次读第 `3005` 行（冷启动）**：
   - 读盘解码出 `data = Arc<MiniBlockCacheableState>`（1 MiB），写入 `PageDataCacheKey`（强引用计数 = 1，**记账 +1 MiB**）。
   - 调用 `scheduler.try_load(&data)`：`MiniBlockScheduler.page_meta` 存 `Some(Arc::downgrade(&data))`（**弱引用**，计数仍为 1）。
   - `PageInfoAndScheduler.cached_data` 存 `Some(Arc::downgrade(&data_any))`（**弱引用**，计数仍为 1）。
   - 构造 `page = Arc::new(page_info_and_scheduler)`，写入 `PooledPageSchedulerCacheKey`，权重仅算壳子 **500 B**（`size_of + estimated_size_bytes()`，不再加 `cached_size_bytes`）；同时在 `pages[3]` 写入 `Arc::downgrade(&page)`。
   - 将 `(page.clone(), data.clone())` 推入本次读取专属的局部变量 `pinned: PinnedPages`（此时 `data` 强引用计数 = 2，`page` 强引用计数 = 2）。
   - 执行 `schedule_ranges`：`self.page_meta.upgrade()` 100% 命中，生成读任务（异步解码 future 会按需 clone 所需 `Arc`）。
   - 本次调度结束，`pinned` 离开作用域自动 drop → `data` 计数回到 1（仅 `PageDataCacheKey`），`page` 计数回到 1（仅 `PooledPageSchedulerCacheKey`）。

2. **热读第 `3010` 行（缓存未满）**：
   - `SharedColumnPages::upgrade_page_and_data(3)` 依次执行两次 O(1) 弱引用升级：
     - `let page = self.pages[3].read().unwrap().upgrade()?;`
     - `let data = page.cached_data.as_ref().map(|w| w.upgrade()).transpose()?;`
   - 将 `(page, data)` 推入本次 `pinned`，直接进入 `schedule_ranges`。
   - **全程零 `metadata_cache` 查找、零锁竞争、零 I/O**。

3. **缓存满，LRU 先淘汰了 `PageDataCacheKey`（无在途读）**：
   - `data` 强引用计数 `1 → 0` → **1 MiB 物理内存立即释放**（绝不泄漏、绝不欠计）。
   - `PooledPageSchedulerCacheKey` 里仅剩 500 B 壳子 + 失效的 `Weak`。
   - 下次读第 `3020` 行：`pages[3].upgrade()` 成功，但 `page.cached_data.upgrade()` 返回 `None` → 自动回退到 miss 路径，重新读盘加载并刷新两条缓存条目。

---

## 四、v4 必须处理好的 5 个边界条件

| 边界场景 | 行为与保障机制 |
| --- | --- |
| **`PageDataCacheKey` 先被淘汰** | 无在途读时 `CachedPageData` 立刻释放；有在途读时由 `PinnedPages` 护航至本次调度结束；下次热读因 `cached_data.upgrade() == None` 自动走 miss 重载 |
| **`PooledPageSchedulerCacheKey` 先被淘汰** | `PageInfoAndScheduler`（500 B）释放，但 `PageDataCacheKey`（1 MiB）仍在缓存；下次读 `pages[3].upgrade()` 返回 `None`，重建 500 B 壳子后直接命中 `PageDataCacheKey`，**0 次元数据 I/O** |
| **禁用缓存（`LanceCache::no_cache()`）** | `metadata_cache` 两边都不保留强引用，但 `initialize_and_pin` 已将 `(page, data)` 写入本次 `PinnedPages`；调度期间安全有效，读完 drop `PinnedPages` 立即全额释放 |
| **非池化路径（`StructuralPrimitiveFieldScheduler::initialize`）** | 不经过 `PageSchedulerPool`、没有外部 `PinnedPages`，需在 `StructuralPrimitiveFieldScheduler` 结构体自身暂存 `retained_page_data: PinnedPages`，随该单次读调度器一起释放 |
| **无需缓存数据的页（`NoCachedPageData`）** | `cache_initialized_page` 不会将 `NoCachedPageData` 写入 `PageDataCacheKey`，因此 `PageInfoAndScheduler.cached_data` 必须保持 `None`（不存 `Weak`），避免误判为已淘汰 |

---

## 五、五代架构演进总览（第 3 页：1 MiB 数据 + 500 B 壳子）

| 版本 | 跨 `FileReader` 免元数据 I/O | 同 `FileReader` 热读开销 | 受 1 GiB 上限管控 | 堆上实际物理内存 | `metadata_cache` 记账 |
| --- | :---: | --- | :---: | ---: | ---: |
| **v0（无缓存）** | 否（每次读盘） | 重建 + 读盘 | 是 | 0（读完释放） | 0 |
| **v1（仅 `PageDataCacheKey`）** | 是 | 重建壳子 + 查缓存锁 | 是 | 1 MiB | 1 MiB |
| **v2（`FileReader` 存 `Arc` 数组）** | 是 | 数组下标 O(1) | **否（会 OOM）** | 1 MiB + 500 B | 1 MiB（驱逐无效） |
| **v3（现状：`Weak` + `PooledKey`）** | 是 | `Weak::upgrade` ×1 O(1) | 是 | 1 MiB + 500 B | **2 MiB + 500 B（2× 双计）** |
| **v4（P0 方案：双 `Weak` + `PinnedPages`）** | 是 | `Weak::upgrade` ×2 O(1) | 是 | 1 MiB + 500 B | **1 MiB + 500 B（精确 1×）** |


先把 Rust 的 `Arc` / `Weak` 讲透，再用一个具体数据（读 `part_0_tokens.lance` 第 0 页，4 MB）按每一步的引用计数走一遍，就完全明白了。

---

### 一、先懂两个 Rust 基础概念：`Arc`（强引用）和 `Weak`（弱引用）

Rust 没有 Java/Go 那种垃圾回收器（GC），它靠**引用计数**决定一块堆内存什么时候释放：

1. **`Arc<T>`（强引用）**
   - 多个地方可以共享同一份堆内存 `T`，内部维护一个计数器 **`strong_count`（强引用数）**。
   - `arc.clone()`：**不拷贝数据**，只是多一个指针，`strong_count += 1`。
   - 一个 `Arc` 离开作用域被销毁（`drop`）：`strong_count -= 1`。
   - **铁律**：只要 `strong_count > 0`，数据就**死活不释放**；一旦 **`strong_count == 0`**，堆内存**立刻释放**。

2. **`Weak<T>`（弱引用）**
   - 通过 `Arc::downgrade(&arc)` 生成，指向同一份数据，但**不增加 `strong_count`**。
   - 也就是说，`Weak` **保不住数据的命**——只要所有 `Arc` 都没了（`strong_count == 0`），就算还有 100 个 `Weak` 指着它，数据依然立刻释放。
   - `Weak` 不能直接读数据，必须先调用 **`weak.upgrade()`**：
     - 如果此时还有 `Arc` 活着（`strong_count > 0`）→ 返回 **`Some(Arc<T>)`**（临时借你一个强引用，用完自动减 1）；
     - 如果所有 `Arc` 都没了（`strong_count == 0`）→ 返回 **`None`**（告诉你数据已经释放了）。

---

### 二、用具体数据走一遍两个 Key 的全过程

假设我们在读 FTS 索引的 **`part_0_tokens.lance`**（第 0 列 `_token_fst_bytes`，第 0 页，数据大小 **4 MB**）。

过程中内存里会产生两个对象：
- **对象 X（`CachedPageData`）**：解码出来的 4 MB FST 字节数组（占堆内存 **4 MB**）。
- **对象 Y（`PageInfoAndScheduler`）**：第 0 页的调度器对象（自身壳子仅 **200 B**，目前内部还存着一个强引用 `Arc(X)`）。

#### 步骤 1：`FileReader #1` 第 1 次读第 0 页（冷读）
1. 查 `metadata_cache` 里的 `PageDataCacheKey(col=0, page=0)` → **未命中**。
2. 从磁盘读 4 MB 并解码生成 **对象 X**（`X.strong_count = 1`）。
3. 写入 `metadata_cache` **第 1 条记录**：
   - Key：`PageDataCacheKey(col=0, page=0)`
   - Value：`Arc(X)` → `X.strong_count` 变成 **2**（当前函数 1 个 + cache 里 1 个）
   - **`metadata_cache` 记账：`+4 MB`**
4. 构造 **对象 Y**（`PageInfoAndScheduler`），把 `Arc(X)` 存进对象 Y 内部：
   - `Y.strong_count = 1`，`X.strong_count` 变成 **3**。
5. 写入 `metadata_cache` **第 2 条记录**：
   - Key：`PooledPageSchedulerCacheKey(col=0, page=0, ...)`
   - Value：`Arc(Y)` → `Y.strong_count` 变成 **2**
   - **`metadata_cache` 记账：`+4 MB + 200 B`**（代码把 X 的 4 MB 又算在了 Y 的重量里！）
6. `FileReader #1` 在自己内部的数组 `pages[0]` 中存入 **`Weak(Y)`**（弱引用，不增加 `Y.strong_count`）。
7. 本次读取结束，函数里的临时变量释放，空闲时状态变成：
   - `X.strong_count = 2`（`PageDataCacheKey` 拿 1 个 + 对象 Y 内部拿 1 个）→ **堆上实际只有 1 份 4 MB**。
   - `Y.strong_count = 1`（**全程序只有 `PooledPageSchedulerCacheKey` 拿着这 1 个强引用**）。
   - `FileReader #1.pages[0]` 拿着 `Weak(Y)`。
   - **`metadata_cache` 总记账 = `4 MB + 4 MB + 200 B = 8 MB`**（实际只用了 4 MB，这就是 2× 双倍计重）。

#### 步骤 2：`FileReader #1` 第 2 次读第 0 页（看 `PooledPageSchedulerCacheKey` 的作用）
- `FileReader #1` 不查 `metadata_cache`，直接对数组调 `self.pages[0].upgrade()`：
  - 因为 `PooledPageSchedulerCacheKey` 拿着 `Arc(Y)`（`Y.strong_count = 1 > 0`），所以 `upgrade()` 立刻返回 **`Some(Arc(Y))`**！
  - 直接用对象 Y 执行调度，省去了查 `metadata_cache` 和重新创建调度器的开销。
- **反过来看**：如果步骤 1 没把 `Arc(Y)` 放进 `PooledPageSchedulerCacheKey`，那么步骤 1 结束时 `Y.strong_count` 直接归 `0`，对象 Y 当场就被释放了，步骤 2 的 `pages[0].upgrade()` 就永远只能拿到 `None`。

#### 步骤 3：`metadata_cache` 满了，LRU 淘汰了 `PooledPageSchedulerCacheKey`
- `metadata_cache` 删掉 `PooledPageSchedulerCacheKey` → 丢掉 `Arc(Y)` → `Y.strong_count` 从 1 降到 **0** → **对象 Y 立刻释放**（如果当年直接把 `Arc(Y)` 存在 `FileReader #1` 自己身上，这里就永远释放不掉，会 OOM）。
- 下次 `FileReader #1` 再调 `pages[0].upgrade()` → 返回 **`None`** → 转而去查 `PageDataCacheKey(col=0, page=0)`，如果 4 MB 对象 X 还在缓存里，就不用重读磁盘，直接重新拼一个对象 Y。

#### 步骤 4：`FileReader #1` 关掉了，新开 `FileReader #2` 读第 0 页（看 `PageDataCacheKey` 的作用）
- `FileReader #2` 是新对象，它的 `pages[0]` 是空的，拿不到 `Weak(Y)`。
- 它直接查 **`PageDataCacheKey(col=0, page=0)`** → **命中！** 直接拿回 `Arc(X)`（4 MB），**不用重新读磁盘和解码**。

---

### 三、现在再看 P0 改造，一秒就能明白

- **为什么不能直接把步骤 1.5 的 `+4 MB` 记账删掉？**
  - 如果只删记账不改引用，当 `metadata_cache` 先淘汰 `PageDataCacheKey` 时，`X.strong_count` 从 2 降到 **1**（因为对象 Y 内部还拿着 1 个 `Arc(X)`）→ `X.strong_count != 0`，**4 MB 物理内存根本没释放**，但缓存记账却减了 4 MB，导致真实内存失控。
- **P0 怎么改（把对象 Y 内部改为存 `Weak(X)`）**：
  - 空闲时 `X.strong_count = 1`（**只有 `PageDataCacheKey` 拿强引用**），所以：
    - `PageDataCacheKey` 记账 **4 MB**；
    - `PooledPageSchedulerCacheKey` 只记账 **200 B**；
    - 总记账 = **4 MB + 200 B**（1×，精确了！）。
  - 热读时：`pages[0].upgrade()` 拿到 `Arc(Y)`，再对 Y 里的 `Weak(X).upgrade()` 拿到 `Arc(X)`，一起放进本次读取的 `PinnedPages`（保证这次读完之前 `X.strong_count >= 1`，不会被中途释放；读完 drop `PinnedPages`）。
  - 淘汰时：一旦 `PageDataCacheKey` 被缓存淘汰，`X.strong_count` 立刻从 1 降到 **0** → **4 MB 物理内存立刻释放**；下次读时 `Weak(X).upgrade()` 返回 `None`，自动重新加载。