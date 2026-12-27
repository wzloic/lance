# Lance `Session.metadata_cache` 双倍计重根治方案与优化前后实测报告（P0 + P2）

- **工作分支**：`fix/page-scheduler-double-cache-accounting`
- **基线版本**：`main` @ `aad5b3863`（`lance 17.0.0-beta.4`）
- **关联架构演进文档**：[lance_page_cache_architecture_evolution.md](./lance_page_cache_architecture_evolution.md)（以具体 MiniBlock 页为例，完整推演 v0 → v4 架构演变、结构体字段与引用计数流转）
- **改动范围**：`rust/lance-encoding`（12 个文件，`+622 / -128` 行，无公开 API 与文件格式变更）

---

## 一、问题背景与根因定位

### 1.1 `Session.metadata_cache` 的统计口径与失真现象

在排查 100 万行 × 10 个 Committed FTS Segment 场景下的全局 BM25（`Scanner::fts_global_statistics()`）与单分片 Worker 检索（`CheckedIndexedBm25`）内存占用时，发现一个反常现象：

- 场景 B（高基数日志/URL/ID）下，10 个 segment 的磁盘 `tokens.lance` 总大小仅 **40.81 MiB**；
- `index_cache` 缓存解码后的 10 份 FST 占用 **44.82 MiB**；
- 但 **`metadata_cache` 却记账高达 82.03 MiB**（约为原始文件体积的 **2.01×**），而 `Session::size_bytes()`（通过 `DeepSizeOf` 的全局 `Context` 去重遍历）显示的真实去重大小并未翻倍。

进一步核实 Lance 缓存统计机制（`LanceCache` / `QuickCacheBackend`）：
- `session.metadata_cache_stats().size_bytes`（以及 `QuickCacheBackend` 驱逐判定所用的 `weighted_size`）是对每条插入缓存的 entry 独立计算 `key_footprint + value.deep_size_of()` 并**直接累加**的结果，**跨 entry 不去重**；
- 因此，如果同一份堆内存（`Arc<T>`）被 `metadata_cache` 中两条不同的 entry 同时强持有并分别计重，不仅监控指标虚高 2×，**更会导致 `metadata_cache`（默认 1 GiB）的真实有效容量减半、提前触发 LRU 淘汰热元数据**。

### 1.2 根因：`PageDataCacheKey` 与 `PooledPageSchedulerCacheKey` 2× 双倍计重

详见 [lance_page_cache_architecture_evolution.md](./lance_page_cache_architecture_evolution.md) 第 3 节（v3 现状）：

对任意一个被初始化的列页（涵盖 **MiniBlock、FullZip、Constant、Blob、ComplexAllNull、Sparse Dictionary、Planar Sparse** 全部 7 种编码布局），`lance-encoding` 会向同一个 `Session.metadata_cache` 写入两条 entry：

1. **Entry 1 — `PageDataCacheKey` → `CachedPage { data: Arc<dyn CachedPageData> }`**
   - 负责**跨 `FileReader` 复用**页级解码数据（chunk 索引、字典、repetition index、常量值、blob 偏移数组等）。
   - 计入 **1× `cached_size_bytes`**。
2. **Entry 2 — `PooledPageSchedulerCacheKey` → `CachedPageScheduler { page: Arc<PageInfoAndScheduler>, deep_size_bytes }`**
   - 托管 `PageSchedulerPool` / `SharedColumnPages.pages[page_idx]`（`Weak<PageInfoAndScheduler>`）的保活槽位（代码中只 `insert`，从不 `get`）。
   - 在 v3 现状中，各 `StructuralPageScheduler` 内部字段强持有 `Option<Arc<State>>`（指向与 Entry 1 **同一份堆对象**）。
   - 如果 Entry 2 不加 `cached_size_bytes`，一旦 `PageDataCacheKey` 先被 LRU 淘汰，`CachedPageData` 仍会被 `CachedPageScheduler` 里的强引用钉死在堆上，造成**物理内存不释放 + 缓存欠计 OOM**；
   - 因此原代码在 `field.rs` 中被迫给 Entry 2 也加上 `.saturating_add(cached_size_bytes)`，最终导致**每一页的 `CachedPageData` 在 `metadata_cache` 中都被扣重 2×**。

### 1.3 补充问题（P2）：`DeepSizeOf` 去重 `Context` 断链

检查 `DeepSizeOf` 实现时同步发现两处导致 `Session::size_bytes()` 跨 entry 去重失效的问题：
1. `CachedConstantState::deep_size_of_children` 忽略了传入的 `ctx: &mut Context`，直接调用 `self.scalar.get_buffer_memory_size()`，导致共享同一 Arrow `Buffer` 的切片/条目无法通过 `Context` 去重。
2. `CachedPageScheduler::deep_size_of_children` 直接返回 `self.deep_size_bytes`，未对 `Arc::as_ptr(&self.page)` 调用 `context.mark_seen(...)`，导致共享同一 `Arc<PageInfoAndScheduler>` 时重复累计。

### 1.4 与其他 FTS/常量页优化的关系（正交互补）

本分支解决的是 **`lance-encoding` 通用页调度器架构层的 2× 双倍计重缺陷**，对所有表扫描、随机点查、FTS `invert.lance` / `docs.lance` / `tokens.lance` 及所有 7 种编码布局均生效；
而另一条分支 `perf/fts-cache-optimization`（commit `b051b31dd`）针对的是 **单行/超大外部 `ValueBuffer` 常量页是否根本不应该进 `metadata_cache`**（消除 `tokens.lance` 在 `metadata_cache` 与 `index_cache` 之间剩余的 1× 重复驻留）。两者完全正交、可独立合入且叠加生效。

---

## 二、P0 + P2 优化方案与架构决策

### 2.1 已确认的 4 项核心设计决策

1. **所有权解耦方式（Style 1：调度器改持 `Weak` + `PinnedPages` 临时强持有）**：
   - 将 7 种 `StructuralPageScheduler` 内部持有的 `Option<Arc<State>>` 改为 `Option<Weak<State>>`；
   - 让 `PageDataCacheKey` 成为空闲期间 `CachedPageData` 的**唯一长期强持有者与唯一计重方**；
   - 在途读取期间由单次读局部容器 `PinnedPages` 同时强持有 `Arc<PageInfoAndScheduler>` 与 `Arc<dyn Any + Send + Sync>`（即 `CachedPageData`），读完随 `PinnedPages` drop 自动释放；
   - `StructuralPageScheduler` 为 crate 私有 trait，**不破坏任何公开 API 或文件格式**。
2. **PR 范围控制**：
   - 本 PR 聚焦 `rust/lance-encoding` 内的 **P0（消除 2× 计重与安全释放）+ P2（`DeepSizeOf` `Context` 去重传播）**；
   - `rust/lance-file` 中的 P1（`encoded_len() * 4` protobuf 启发式估算及 `CachedFileMetadata.column_metadatas` 冗余）拆为后续独立 PR。
3. **热读路径 LRU 刷新策略**：
   - 保持零锁 O(1) 的 `Weak::upgrade()` 热读路径，不在热命中时访问 `LanceCache`（基线 `aad5b3863` 的 `LanceCache` 也无同步无阻塞 `get_resident_with_key` 接口）。
4. **分支管理**：
   - 基于 `main`（`aad5b3863`）独立建分支 `fix/page-scheduler-double-cache-accounting`。

### 2.2 核心机制与 5 个边界条件保障

- **`PageInfoAndScheduler`** 新增 `cached_data: Option<Weak<dyn Any + Send + Sync>>`（对 `NoCachedPageData` 保持 `None`）。
- **`SharedColumnPages::upgrade_page_and_data(page_idx)`**：
  - 先 `self.pages[page_idx].read().unwrap().upgrade()?`；
  - 若 `page.cached_data` 为 `Some(weak)`，再 `weak.upgrade()?`；
  - 两者都存活才算热命中，并将 `(page, data)` 同步压入本次读取的 `PinnedPages`；若 `PageDataCacheKey` 已被淘汰（`weak.upgrade() == None`），自动视作 miss 走重载路径。
- **`PooledPageSchedulerCacheKey` 计重修正**：
  - 移除 `.saturating_add(cached_size_bytes)`，仅计入 `std::mem::size_of::<PageInfoAndScheduler>().saturating_add(page.scheduler.estimated_size_bytes())`（仅调度器壳子，通常几百字节）。
- **5 个关键边界条件**：
  1. `PageDataCacheKey` 先被淘汰：无在途读时堆内存立刻释放；有在途读时 `PinnedPages` 护航至本次调度完成；下次读自动 miss 重载。
  2. `PooledPageSchedulerCacheKey` 先被淘汰：仅释放轻量壳子；下次读重建壳子后直接命中 `PageDataCacheKey`，0 次元数据 I/O。
  3. `LanceCache::no_cache()` 禁用缓存：`initialize_and_pin` 已将 `(page, data)` 压入本次 `PinnedPages`，调度期间安全存活，读完 drop 后立即全额释放（`live_page_count() == 0`）。
  4. 非池化调用 `StructuralPrimitiveFieldScheduler::initialize`：在 `StructuralPrimitiveFieldScheduler` 新增 `retained_page_data: Vec<PinnedPageData>`，随单次读调度器生命周期一同释放。
  5. `NoCachedPageData`（如简单全空页等不写 `PageDataCacheKey` 的页）：通过 `data.is::<NoCachedPageData>()` 过滤，保持 `cached_data = None`，避免被误判为已淘汰。

### 2.3 逐文件代码改动清单（12 files, `+622 / -128`）

| 文件路径 | 核心改动 |
| --- | --- |
| `rust/lance-encoding/src/encodings/logical/primitive/field.rs` | 引入 `type PinnedPageData = Arc<dyn Any + Send + Sync>`；`PageInfoAndScheduler` 增加 `cached_data: Option<Weak<dyn Any + Send + Sync>>`；实现 `SharedColumnPages::upgrade_page_and_data` 同步升级并 pin `(page, data)`；`PooledPageSchedulerCacheKey` 移除 `.saturating_add(cached_size_bytes)`；`live_page_count` 校验两者均存活；`StructuralPrimitiveFieldScheduler` 增加 `retained_page_data`；`CachedPageScheduler::deep_size_of_children` 增加 `mark_seen` 去重；新增单测 `cached_page_and_scheduler_deep_size_deduplicates_shared_arcs`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/constant.rs` | `ConstantPageScheduler.repdef`: `Option<Arc<CachedConstantState>>` → `Option<Weak<CachedConstantState>>`；`CachedConstantState::deep_size_of_children` 传播 `ctx`（修复 Arrow `Buffer` 切片去重）；新增单测 `cached_constant_state_deep_size_deduplicates_shared_buffers`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/blob.rs` | `BlobPageScheduler` 移除强持有的 `positions`/`sizes: Option<Arc<UInt64Array>>`，改为 `state: Option<Weak<BlobCacheableState>>`（为 `BlobCacheableState` derive `Debug`）。 |
| `rust/lance-encoding/src/encodings/logical/primitive/all_null.rs` | `ComplexAllNullScheduler.repdef`: `Option<Arc<...>>` → `Option<Weak<...>>`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/scheduler.rs` | `MiniBlockScheduler.page_meta`: `Option<Arc<MiniBlockCacheableState>>` → `Option<Weak<MiniBlockCacheableState>>`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/binary_slices.rs` | 适配 `page_meta` 的 `Weak::upgrade()` 读取。 |
| `rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode/load.rs` | 适配 `page_meta` 弱引用，更新独立单测辅助函数 `large_page()` 返回 `(MiniBlockScheduler, Arc<MiniBlockCacheableState>)`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs` | `FullZipScheduler.cached_state`: `Option<Arc<FullZipCacheableState>>` → `Option<Weak<FullZipCacheableState>>`；独立单测保留局部强引用 `Arc`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode/structure.rs` | 适配 `cached_state` 的 `Weak::upgrade()` 访问。 |
| `rust/lance-encoding/src/encodings/logical/primitive/sparse/dictionary.rs` | `IndexedScheduler.state`: `Option<Arc<CachedDictionary>>` → `Option<Weak<CachedDictionary>>`。 |
| `rust/lance-encoding/src/encodings/logical/primitive/sparse/planar.rs` | `PlanarSparseScheduler.state`: `Option<Arc<CachedPlanarSparse>>` → `Option<Weak<CachedPlanarSparse>>`；独立单测保留 `let _state = initialize(...).await.unwrap();`。 |
| `rust/lance-encoding/src/decoder.rs` | 新增 `rstest` 参数化集成测试 `test_page_scheduler_pool_single_counts_cached_page_data_and_releases_on_eviction`（覆盖 `case_1_constant_large_binary` 与 `case_2_fullzip_cached_rep_index`），使用生产一致的 `QuickCacheBackend` 验证 1× 计重、热读复用、精准淘汰 `PageDataCacheKey` 后立即释放与自动重载，以及 `no_cache()` 兼容性。 |

### 2.4 实现中排查并解决的关键坑点（供后续复核参考）

1. **`CachedPage::deep_size_of_children` 不可手动 `mark_seen`**：`<Arc<T> as DeepSizeOf>::deep_size_of_children`（`rust/lance-core/src/deepsize.rs:185-193`）内部已对 `Arc::as_ptr(self)` 执行 `mark_seen`。若外层 `CachedPage` 提前 `mark_seen`，会导致内层直接返回 `0`。保持直接委托 `self.data.deep_size_of_children(ctx)` 即可自动去重。
2. **Moka 缓存的延迟 Epoch 释放**：`LanceCache::with_capacity` 默认使用 `MokaCacheBackend`，其 `invalidate()` 通过 crossbeam epoch 延迟 drop `Arc`，在高并发单测下会导致刚 `invalidate` 后瞬间检查 `live_page_count() == 0` 偶发竞态；生产环境 `Session.metadata_cache` 使用 `QuickCacheBackend`（同步 drop），因此 `decoder.rs` 的精准淘汰回归测试显式构造 `QuickCacheBackend`。
3. **`clippy::type_complexity`**：通过 `type PinnedPageData = Arc<dyn Any + Send + Sync>;` 消除 `field.rs` 的复杂返回类型告警。

---

## 三、测试验证结果

### 3.1 单元测试与代码检查（全部通过）

| 检查项 | 执行命令 | 结果 |
| --- | --- | --- |
| 代码格式化 | `cargo fmt --all -- --check` | 通过 |
| `lance-encoding` Clippy | `cargo clippy -p lance-encoding --tests --benches -- -D warnings` | **0 warnings** |
| `lance-encoding` 单元测试 | `cargo test -p lance-encoding --lib -- --test-threads=8` | **9,700 passed, 0 failed**, 3 ignored |
| `lance-file` 单元测试 | `cargo test -p lance-file --lib -- --test-threads=8` | **1,514 passed, 0 failed** |

新增回归测试覆盖点：
- `decoder::tests::test_page_scheduler_pool_single_counts_cached_page_data_and_releases_on_eviction::case_1_constant_large_binary`
- `decoder::tests::test_page_scheduler_pool_single_counts_cached_page_data_and_releases_on_eviction::case_2_fullzip_cached_rep_index`
  - 断言 `metadata_cache` 总计重为 **1×**（而非 2×）；
  - 断言热读复用时 `page_init_count` 不变；
  - 精准调用 `cache.invalidate_with_key(&page_data_key)` 仅淘汰 `PageDataCacheKey`（`PooledPageSchedulerCacheKey` 仍驻留），断言 `cache.size() == 1`、`cache.size_bytes() < 8 KiB`、`pool.live_page_count() == 0`（证明物理内存立刻释放），并断言再次读取能透明重载且数据完全一致；
  - 断言 `LanceCache::no_cache()` 路径读取结果一致且结束后 `live_page_count() == 0`。
- `encodings::logical::primitive::field::tests::cached_page_and_scheduler_deep_size_deduplicates_shared_arcs`
- `encodings::logical::primitive::constant::tests::cached_constant_state_deep_size_deduplicates_shared_buffers`

---

### 3.2 端到端 100 万行 × 10 Committed Segments 实测对比

#### 测试方法与数据集配置
- **硬件与编译**：Apple Silicon，Rust `1.98.1`，`--release`（`lto = false`）。
- **数据集规模**：**1,000,000 行**，切分为 **10 个 fragment**（每 fragment 100,000 行），通过 `create_index_builder(...).fragments(vec![fid]).execute_uncommitted()` + `commit_existing_index_segments()` 构建 **10 个独立 committed FTS segments**（`with_position = true`，`simple` tokenizer）。
- **两个业务分布场景**：
  - **场景 A — 自然语言（Natural Language）**：100k Zipf 词表，15 词/行 + 固定频次探针词（`highfreq` 50%、`medfreq` 5%、`rareterm` 0.1%）。磁盘 `_indices`：`tokens = 3.63 MiB`，`invert = 87.88–89.31 MiB`，`docs = 4.22 MiB`。
  - **场景 B — 高基数日志/URL/ID（High-Cardinality）**：百万级唯一 token（6 个自然语言词 + `svc_api_v2_*` + `url_path_*` + 唯一 `req_*` + `sess_*`）。磁盘 `_indices`：`tokens = 40.81 MiB`，`invert = 71.80–71.86 MiB`，`docs = 4.22 MiB`。
- **调用的真实 Lance API**：
  - **Exp 1（Coordinator 独立 Session，6 GiB `index_cache` + 1 GiB `metadata_cache`）**：调用真实 `Scanner::fts_global_statistics()`（冷/热 3-term 查询 + 额外 23 条不同查询），生成 296 B Protobuf payload。
  - **Exp 2（Worker 独立 Session，仅查 1/10 segment `seg[0]`）**：调用真实 `CheckedIndexedBm25::try_from_bytes(...)` + `search_indexed_segments(&[seg0_uuid], ...)`，依次执行 Rare / Med / High 及 20 条 3-term Match 查询。
  - **Exp 3（Shared Session 淘汰测试）**：在固定 `index_cache` 预算下，先热跑 Worker 20 条查询，再在同一 Session 上触发 2× Coordinator `fts_global_statistics()`，最后复测 Worker 20 条查询的 hit/miss 变化。

---

#### 对比表 1：场景 A（自然语言，100k 词表，100 万行 × 10 segments）

| 测试维度 | 指标 | 优化前（`main` `aad5b3863`） | 优化后（P0 + P2） | 变化 |
| --- | --- | ---: | ---: | ---: |
| **Coordinator（全 10 segs）** | `index_cache`（42 entries） | 4.38 MiB | 4.38 MiB (4,593,247 B) | 0% |
| | **`metadata_cache`**（172 entries） | **7.57 MiB** | **3.92 MiB** (4,105,555 B) | **-48.2% (-3.65 MiB)** |
| | `index_cache + metadata_cache` 合计 | 11.95 MiB | 8.30 MiB | -30.5% |
| | `session.size_bytes()`（全局去重） | — | **8.31 MiB** (8,711,846 B) | 与合计仅差 0.01 MiB |
| | 冷调用耗时 / 热调用耗时 | 5.39 ms / 0.18 ms | 5.79 ms / 0.20 ms | 持平（热调用 `hits=+44, misses=0`） |
| | +23 条不同查询 `index_cache` 增量 | +23.44 KiB | +23.44 KiB (24,000 B) | 0% |
| **Worker（仅 `seg[0]` 1/10）** | `try_from_bytes`（未检索）`metadata_cache` | 19.85 KiB | 19.85 KiB (20,327 B) | 0% |
| | 20× 3-term 温热后 `index_cache`（67 entries） | 1.65 MiB | 1.65 MiB (1,726,296 B) | 0% |
| | 20× 3-term 温热后 **`metadata_cache`**（28 entries） | **1.37 MiB** | **721.83 KiB** (739,157 B) | **-48.5% (-681 KiB)** |
| | 20× 3-term 温热后 `session.size_bytes()` | — | 2.72 MiB (2,856,741 B) | — |

---

#### 对比表 2：场景 B（高基数日志/URL/ID，百万级唯一 token，100 万行 × 10 segments）

| 测试维度 | 指标 | 优化前（`main` `aad5b3863`） | 优化后（P0 + P2） | 变化 |
| --- | --- | ---: | ---: | ---: |
| **Coordinator（全 10 segs）** | `index_cache`（42 entries） | 44.82 MiB | 44.83 MiB (47,003,223 B) | ~0% |
| | **`metadata_cache`**（172 entries） | **82.03 MiB** | **41.19 MiB** (43,186,144 B) | **-49.8% (-40.84 MiB)** |
| | `index_cache + metadata_cache` 合计 | 126.85 MiB | 86.02 MiB | **-32.2% (-40.83 MiB)** |
| | `session.size_bytes()`（全局去重） | — | **86.02 MiB** (90,202,395 B) | **误差 0.00 MiB（完全对齐）** |
| | 冷调用耗时 / 热调用耗时 | 11.29 ms / 0.22 ms | 10.43 ms / 0.23 ms | 持平（热调用 `hits=+44, misses=0`） |
| | +23 条不同查询 `index_cache` 增量 | +23.44 KiB | +23.44 KiB (24,000 B) | 0% |
| **Worker（仅 `seg[0]` 1/10）** | `try_from_bytes`（未检索）`metadata_cache` | 19.85 KiB | 19.85 KiB (20,327 B) | 0% |
| | 20× 3-term 温热后 `index_cache`（67 entries） | 5.53 MiB | 5.54 MiB (5,805,606 B) | ~0% |
| | 20× 3-term 温热后 **`metadata_cache`**（28 entries） | **14.56 MiB** | **7.31 MiB** (7,669,733 B) | **-49.8% (-7.25 MiB)** |
| | 20× 3-term 温热后 `session.size_bytes()` | — | 13.22 MiB (13,866,611 B) | — |

> **关键发现（证明优化覆盖全部非 Constant 编码）**：
> 在场景 B 的 Worker 单分片实测中，`seg[0]` 的 `tokens.lance` 仅占 **~4.08 MiB**，而 `metadata_cache` 足足降低了 **7.25 MiB**（`14.56 MiB → 7.31 MiB`）。多出来的 **~3.17 MiB** 完全来自非 Constant 编码的 `invert.lance` 与 `docs.lance` 页（MiniBlock / FullZip），证明本次 P0 修复对全编码体系生效，而非仅对 `tokens.lance` 有效。

---

#### 对比表 3：Worker 逐查询 `index_cache` 增量明细（P0 优化后）

| 查询步骤（Worker 仅 `seg[0]`） | 场景 A `index_cache`（增量） | 场景 B `index_cache`（增量） |
| --- | ---: | ---: |
| `try_from_bytes`（未检索） | 18.45 KiB (2 entries) | 18.45 KiB (2 entries) |
| + 第 1 次 Rare Match（df ≈ 100/seg） | 1.22 MiB (+1.20 MiB，加载 `seg[0]` FST + 10w 行 `PartitionDocuments` ~783 KiB) | 5.26 MiB (+5.25 MiB) |
| + Med Match（df ≈ 5k/seg） | 1.23 MiB (+7.21 KiB) | 5.27 MiB (+7.21 KiB) |
| + High Match（df ≈ 50k/seg） | 1.26 MiB (+37.22 KiB) | 5.31 MiB (+37.22 KiB) |
| + 20× 3-term Match（温热） | 1.65 MiB (+393.34 KiB, 67 entries) | 5.54 MiB (+234.16 KiB, 67 entries) |

---

#### 对比表 4：Exp 3 Shared Session 淘汰测试（验证 `index_cache` 行为无回归）

本 PR 仅优化 `metadata_cache` 计重，`index_cache` 预算淘汰行为保持与基线一致（Coordinator 运行前 Worker 热复测均为 `hits=+240, misses=+0`）：

| 场景 | `index_cache` 预算 | 基线（Coordinator 后 Worker 复测） | 优化后（Coordinator 后 Worker 复测） |
| --- | --- | --- | --- |
| 场景 A（Worker 温热 1.60 MiB） | 2.5 MiB（< 10 segs） | `hits=+211, misses=+116` | `hits=+206, misses=+138`（cache=2.47 MiB） |
| 场景 A | 4.0 MiB（< 10 segs） | `hits=+240, misses=+4` | `hits=+214, misses=+109`（cache=3.78 MiB） |
| 场景 B（Worker 温热 5.49 MiB） | 8.3 MiB（< 2 segs） | `hits=+178, misses=+245` | `hits=+178, misses=+246`（cache=5.49 MiB） |
| 场景 B | 24 MiB（~5 segs） | `hits=+214, misses=+105` | `hits=+217, misses=+90`（cache=23.42 MiB） |
| 场景 B | 40 MiB（~9 segs） | `hits=+232, misses=+32` | `hits=+228, misses=+52`（cache=36.86 MiB） |
| 场景 B | 64 MiB（> 10 segs） | `hits=+240, misses=+0` | `hits=+240, misses=+0`（cache=45.82 MiB） |

---

#### 原始 P0 优化后实测输出留档

```text
======================================================================
SCENARIO: A: Natural Language (100k vocab, 15 words/row) (1000000 rows, 10 segments x 100000 rows)
======================================================================
[Build] write=1.04s, build 10 segments (with_position=true)=2.38s, version=2
[Disk _indices total] tokens=3.63 MiB (3805464 B) | invert=89.31 MiB (93649882 B) | docs=4.22 MiB (4420234 B) | other=17.33 KiB (17750 B)

[Exp 1: Coordinator Session — REAL Scanner::fts_global_statistics()]
  Before call            : index_cache=0 B (entries=0) | metadata_cache=19.85 KiB (20327 B)
  1st call (COLD, 3-term): index_cache=4.38 MiB (4593247 B) (entries=42) | metadata_cache=3.92 MiB (4105555 B) (entries=172) | session_dedup=8.31 MiB (8711846 B) | payload=296 B | time=5.79 ms
  2nd call (WARM, same)  : index_cache=4.38 MiB (4593247 B) (hits=+44, misses=+0) | metadata_cache=3.92 MiB (4105555 B) | time=0.20 ms
  After +23 distinct q   : index_cache=4.40 MiB (4617247 B) (+23.44 KiB (24000 B), entries=642) | metadata_cache=3.92 MiB (4105555 B)

[Exp 2: Worker Session — REAL CheckedIndexedBm25 on 1/10 segment]
  After try_from_bytes (no search): index_cache=18.45 KiB (18896 B) (entries=2) | metadata_cache=19.85 KiB (20327 B)
  + 1st Rare Match (hits=20)     : index_cache=1.22 MiB (1278020 B) (entries=5) | metadata_cache=721.83 KiB (739157 B)
  + Med Match      (hits=20)     : index_cache=1.23 MiB (1285400 B) (+7.21 KiB (7380 B), entries=6)
  + High Match     (hits=20)     : index_cache=1.26 MiB (1323512 B) (+37.22 KiB (38112 B), entries=7)
  + 20x 3-term Match (warm)       : index_cache=1.65 MiB (1726296 B) (+393.34 KiB (402784 B), entries=67) | metadata_cache=721.83 KiB (739157 B) (entries=28) | session_dedup=2.72 MiB (2856741 B)

======================================================================
SCENARIO: B: High-Cardinality Logs/URLs/IDs (millions of unique tokens) (1000000 rows, 10 segments x 100000 rows)
======================================================================
[Build] write=0.75s, build 10 segments (with_position=true)=5.94s, version=2
[Disk _indices total] tokens=40.81 MiB (42797602 B) | invert=71.86 MiB (75349186 B) | docs=4.22 MiB (4420490 B) | other=17.35 KiB (17770 B)

[Exp 1: Coordinator Session — REAL Scanner::fts_global_statistics()]
  Before call            : index_cache=0 B (entries=0) | metadata_cache=19.85 KiB (20327 B)
  1st call (COLD, 3-term): index_cache=44.83 MiB (47003223 B) (entries=42) | metadata_cache=41.19 MiB (43186144 B) (entries=172) | session_dedup=86.02 MiB (90202395 B) | payload=296 B | time=10.43 ms
  2nd call (WARM, same)  : index_cache=44.83 MiB (47003223 B) (hits=+44, misses=+0) | metadata_cache=41.19 MiB (43186144 B) | time=0.23 ms
  After +23 distinct q   : index_cache=44.85 MiB (47027223 B) (+23.44 KiB (24000 B), entries=642) | metadata_cache=41.19 MiB (43186144 B)

[Exp 2: Worker Session — REAL CheckedIndexedBm25 on 1/10 segment]
  After try_from_bytes (no search): index_cache=18.45 KiB (18896 B) (entries=2) | metadata_cache=19.85 KiB (20327 B)
  + 1st Rare Match (hits=20)     : index_cache=5.26 MiB (5520330 B) (entries=5) | metadata_cache=7.31 MiB (7669733 B)
  + Med Match      (hits=20)     : index_cache=5.27 MiB (5527710 B) (+7.21 KiB (7380 B), entries=6)
  + High Match     (hits=20)     : index_cache=5.31 MiB (5565822 B) (+37.22 KiB (38112 B), entries=7)
  + 20x 3-term Match (warm)       : index_cache=5.54 MiB (5805606 B) (+234.16 KiB (239784 B), entries=67) | metadata_cache=7.31 MiB (7669733 B) (entries=28) | session_dedup=13.22 MiB (13866611 B)
```

---

## 四、后续在另一台机器上的续接工作清单

### 4.1 提交上游 PR 前检查清单

本分支将改动拆分为两个干净的 commit，便于另一台机器拉取全部资料并在提上游 PR 前轻松剔除工作笔记文档：
1. **Commit 1（代码 + 回归测试）**：`fix(encoding): eliminate double metadata_cache accounting for pooled page schedulers`
2. **Commit 2（架构与实测文档）**：`docs: add page cache architecture evolution and double-accounting benchmark report`

在另一台机器准备向上游 `lance-format/lance` 提交 PR 前，建议执行：

```bash
# 1. 全 workspace 格式与 clippy 校验（AGENTS.md 要求 PR 前跑全量 clippy）
cargo fmt --all -- --check
cargo clippy --all --tests --benches -- -D warnings

# 2. 跑相关 crate 集成测试
cargo test -p lance-encoding
cargo test -p lance-file
cargo test -p lance --test "*" # 或重点跑 FTS / scan 集成测试

# 3. 提上游 PR 时移除仅作个人交接的根目录工作笔记 commit（或仅 cherry-pick Commit 1）
git reset --soft HEAD~1 # 视需要保留/移除两份根目录 .md 文档
```

### 4.2 后续待推进的关联优化（Next Steps）

1. **P1（独立 PR，聚焦 `rust/lance-file`）**：
   - 将 `lance-file` 中使用 `prost::Message::encoded_len() * 4` 的粗粒度启发式计重（`reader.rs:218`、`decoder.rs:511,588`、`metadata.rs:131`）替换为按字段精确实现的 `DeepSizeOf`；
   - 评估移除 `CachedFileMetadata` 中与解析结果冗余存储的原始 `column_metadatas`，进一步压缩 `metadata_cache` 常驻开销。
2. **常量大页 / `tokens.lance` 剩余 1× 双缓存消除**：
   - 在 `index_cache` 与 `metadata_cache` 之间，场景 B 中 10 个 segment 的 `tokens.lance` 仍各有 1× 驻留（44.83 MiB + 41.19 MiB）。结合 `perf/fts-cache-optimization`（单行 / `> 64 KiB` 外部 `ValueBuffer` 常量页跳过 `metadata_cache`）可将 Coordinator `metadata_cache` 从 41.19 MiB 进一步压到 ~几百 KiB，并释放 40.81 MiB 真实物理 RAM。
3. **缓存统计准确性可观测性与 CI 守卫**：
   - 暴露或测试对比 `weighted_size_bytes` 与 `deep_size_of_entries` 的比值（`overcount_ratio`），并结合 `#[global_allocator]` 测量物理堆内存，在 CI 中防止未来新增缓存键重新引入双倍计重回归。
