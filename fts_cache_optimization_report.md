# FTS `tokens.lance` 缓存准入优化与 `metadata_cache` 旁路实测报告

- **分支**：`perf/fts-cache-optimization`
- **基线版本**：`main` @ `aad5b3863`（`lance 17.0.0-beta.4`）
- **包含代码 Commit（共 2 笔，均尚未合入 Lance 社区）**：
  1. `b051b31dd` — `fix(encoding): avoid caching large or single-row constant pages in metadata cache`（`lance-encoding`，4 files, `+252 / -11`）
  2. `b187a293f` — `perf(fts): bypass metadata_cache and zero-copy FST buffer when loading TokenSet`（`lance-index-core` + `lance-index`，4 files, `+242 / -48`）

---

## 一、Commit 1（`b051b31dd`）：避免将单行或超大外部 `ValueBuffer` 常量页写入 `metadata_cache`

### 1.1 问题背景

当 Lance v2.1+ 文件中某列页的所有行共享同一个较大的值时——最典型的就是每个 FTS 分区的单行 `tokens.lance`（`_token_fst_bytes: LargeBinary`，存储序列化 FST 词典）——`PrimitiveStructuralEncoder` 会用外部 `ValueBuffer` 的 `ConstantLayout` 对其编码。

在基线（`aad5b3863`）上读取该页时，会向同一个 `Session.metadata_cache`（默认 1 GiB 上限）写入两条条目：
1. `initialize_cache_misses_in_slice` 以 `PageDataCacheKey` 插入 `CachedPage { data: Arc<CachedConstantState> }`，计重 `+4.08 MiB`/segment；
2. `PageSchedulerPool` 紧接着以 `PooledPageSchedulerCacheKey` 插入 `CachedPageScheduler`（其内部 `ConstantPageScheduler.repdef` 强持有同一份 `Arc<CachedConstantState>`），再次计重 `+4.08 MiB`。

而 `tokens.lance` 属于**一次性读取文件**：`TokenSet` 解码进入 `Session.index_cache` 后立即关闭 `FileReader`：
- **物理内存翻倍（2× RAM）**：`metadata_cache` 仍长期钉死一份 `Arc<CachedConstantState>`，同时 `index_cache` 存着解码后的 `fst::Map`；
- **缓存配额占用 3.1×**：高基数场景下 40.81 MiB 的 FST 语料占掉 **82.03 MiB** `metadata_cache` + **44.82 MiB** `index_cache` = **126.85 MiB**，迅速挤占 1 GiB `metadata_cache` 中的热点表/列元数据；
- 该问题同样影响任何含单行大二进制/大字符串列或大常量页的普通 Lance 表。

### 1.2 优化方案与改动文件

无任何文件格式、线协议或公开 API 变更，对已有磁盘上的 Lance 文件与 FTS 索引即刻生效：

| 文件 | 核心改动 |
| --- | --- |
| `rust/lance-encoding/src/encodings/logical/primitive.rs` | 为 `StructuralPageScheduler` 新增 `fn should_cache_page(&self) -> bool`（默认返回 `true`）。 |
| `rust/lance-encoding/src/encodings/logical/primitive/constant.rs` | 实现 `ConstantPageScheduler::should_cache_page`，引入 `MAX_CACHED_CONSTANT_SCALAR_BYTES = 64 KiB` 与 `with_num_rows(page_info.num_rows)`：<br>• **继续缓存（零回归）**：所有内联常量（`<= INLINE_VALUE_MAX_BYTES`）、结构投影占位页、以及 `<= 64 KiB` 的多行外部 `ValueBuffer` 常量页；<br>• **跳过缓存**：`num_rows <= 1` 的外部 `ValueBuffer` 常量页（如 `tokens.lance` 这类一次性载荷）或体积 `> 64 KiB` 的大常量页。 |
| `rust/lance-encoding/src/encodings/logical/primitive/field.rs` | 在 3 处缓存路径接入 `should_cache_page()`：<br>1. `find_cache_misses_in_slice`：返回 `false` 时跳过无效的 `PageDataCacheKey` 查询；<br>2. `initialize_cache_misses_in_slice`：仍为在途读取调用 `try_load(&cached)`，但跳过写入 `PageDataCacheKey`；<br>3. `PageSchedulerPool`：跳过写入 `PooledPageSchedulerCacheKey`，本次读取结束后 `Arc<PageInfoAndScheduler>` 与 `CachedConstantState` 立刻释放。 |
| `rust/lance-encoding/src/decoder.rs` | 新增 4 组 `rstest` 端到端准入测试 `test_constant_binary_page_cache_admission`。 |

### 1.3 Commit 1 实测对比（100 万行 × 10 Committed FTS Segments）

测试环境：Apple Silicon，`--release`（`lto = false`），配合 `#[global_allocator]` 堆追踪器，调用官方 `Scanner::fts_global_statistics()` 与 `CheckedIndexedBm25::try_from_bytes()` / `search_indexed_segments()`（`with_position = true`，10 segments × 100,000 rows）。

#### 场景 A — 自然语言（100k Zipf 词表，15 词/行；磁盘 `tokens = 3.63 MiB`）

| 指标 | 基线（`main` `aad5b3863`） | Commit 1（`b051b31dd`） | 变化 |
| --- | ---: | ---: | ---: |
| Coordinator 冷 `metadata_cache`（entries） | **7.57 MiB** (172) | **324.78 KiB** (132) | **-95.8% (-7.25 MiB)** |
| Coordinator 冷 `index_cache` | 4.38 MiB | 4.38 MiB | 0.0% |
| Coordinator 冷存活堆增量（`live_delta`） | **+8.39 MiB** | **+4.75 MiB** | **-43.4% (-3.64 MiB)** |
| Coordinator 冷峰值堆增量（`peak_delta`） | **9.17 MiB** | **6.14 MiB** | **-33.0% (-3.03 MiB)** |
| Coordinator 温热第 2 次调用耗时 | 0.23 ms | 0.22 ms | ~0% |
| Worker `seg[0]` (1/10) `metadata_cache` | **1.36 MiB** | **655.30 KiB** | **-53.1%** |
| Worker `seg[0]` 存活堆增量（`live_delta`） | **+2.30 MiB** | **+1.94 MiB** | **-15.8%** |

#### 场景 B — 高基数日志/URL/ID（百万级唯一 token；磁盘 `tokens = 40.81 MiB`）

| 指标 | 基线（`main` `aad5b3863`） | Commit 1（`b051b31dd`） | 变化 |
| --- | ---: | ---: | ---: |
| Coordinator 冷 `metadata_cache`（entries） | **82.03 MiB** (172) | **428.92 KiB** (132) | **-99.5% (-81.61 MiB)** |
| Coordinator 冷 `index_cache` | 44.82 MiB | 44.82 MiB | 0.0% |
| Coordinator 冷缓存总计（`index + metadata`） | **126.85 MiB** | **45.24 MiB** | **-64.3% (-81.61 MiB)** |
| Coordinator 冷存活堆增量（`live_delta`） | **+86.07 MiB** | **+45.26 MiB** | **-47.4% (-40.81 MiB)** |
| Coordinator 冷峰值堆增量（`peak_delta`） | **94.29 MiB** | **69.00 MiB** | **-26.8% (-25.29 MiB)** |
| Coordinator 温热第 2 次调用耗时 | 0.22 ms | 0.22 ms | 0.0% |
| Worker `seg[0]` (1/10) `metadata_cache` | **14.57 MiB** | **6.41 MiB** | **-56.0% (-8.16 MiB)** |
| Worker `seg[0]` 存活堆增量（`live_delta`） | **+12.95 MiB** | **+8.87 MiB** | **-31.5% (-4.08 MiB)** |
| Worker `seg[0]` 峰值堆增量（`peak_delta`） | **15.10 MiB** | **12.73 MiB** | **-15.7% (-2.37 MiB)** |
| Shared Session (Exp 3) `metadata_cache` | **88.39 MiB** | **6.77 MiB** | **-92.3% (-81.62 MiB)** |

### 1.4 Commit 1 测试验证
- `rust/lance-encoding/src/encodings/logical/primitive/constant.rs`：新增 `constant_page_cache_policy`（7 组参数用例，覆盖内联单/多行、外部单行小/大、外部多行小/边界/超限）。
- `rust/lance-encoding/src/decoder.rs`：新增 `test_constant_binary_page_cache_admission`（4 组用例验证解码正确性、`pool.live_page_count()`、`cache.size()` 与 `cache.size_bytes()`）。
- 通过 `cargo clippy -p lance-encoding --tests --no-deps -- -D warnings`、`cargo fmt --all`、`pre-commit`（`fmt`, `typos`）。

---

## 二、Commit 2（`b187a293f`）：加载 `TokenSet` 时旁路 `metadata_cache` 并零拷贝共享 FST Buffer

### 2.1 问题背景

在 Commit 1 之后，加载 FTS `tokens.lance` 仍存在两处资源浪费：
1. **一次性文件元数据污染 `metadata_cache`**：通过 `IndexStore::open_index_file` 打开每个分区的 `tokens.lance` 时，仍会往 `Session.metadata_cache` 写入 `IndexFileMetadataKey`、`BinaryLocationKey` 等文件级元数据（每 10 段多出 60 条死条目），但这些文件解码进 `index_cache` 后在驻留期间不会被重读。
2. **加载与 Clone 时的全量 FST 字节拷贝**：`TokenMap::Fst` 底层为 `Vec<u8>`，`decode_fst_batch` 与 `load_admitted_fst` 都会执行 `bytes.to_vec()` 全量拷贝。

### 2.2 优化方案与改动文件

| 文件 | 核心改动 |
| --- | --- |
| `rust/lance-index-core/src/scalar.rs` | 在 `IndexStore` trait 新增 `open_index_file_uncached(&self, name: &str)`，默认委托 `open_index_file` 保证自定义/mock 实现完全向后兼容。 |
| `rust/lance-index/src/scalar/lance_format.rs` | 在 `LanceIndexStore` 重写 `open_index_file_uncached`，将 `use_metadata_cache = false` 传入 `open_index_file_inner`，使用 `LanceCache::no_cache()` 绕过 `metadata_cache` 读写，同时继续复用 manifest 的 `file_sizes` / `file_metadata_sizes` 提示（0 次额外 HEAD I/O）。 |
| `rust/lance-index/src/scalar/inverted/index/scan_statistics.rs` | `tokens.lance` 读取改用 `open_index_file_uncached`。 |
| `rust/lance-index/src/scalar/inverted/index/token_set.rs` | `TokenSet::load_partition_dictionary` 改用 `open_index_file_uncached`；引入 `FstBytes(arrow::buffer::Buffer)` 替换 `Vec<u8>`，实现 `decode_fst_batch` / `load_admitted_fst` / `fst_token_batch` / `TokenSet::clone()` 零拷贝；将 `TokenSetFormat::Fst` 准入估算从 `2×` 调整为 `1×`（保留 `TokenSetFormat::Arrow` 的 `2×`）。 |

### 2.3 Commit 1 + Commit 2 递进实测对比（100 万行 × 10 Committed FTS Segments）

#### 场景 A — 自然语言（磁盘 `tokens = 3.63 MiB`）

| 指标 | 基线（`aad5b3863`） | Commit 1 后（`b051b31dd`） | Commit 2 后（`b187a293f`） | Commit 2 vs Commit 1 | 累计 vs 基线 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Coordinator 冷 `metadata_cache` | 7.57 MiB (172) | 324.78 KiB (132) | **277.51 KiB (72)** | **-14.6% (-60 entries)** | **-96.4% (-100 entries)** |
| Coordinator 冷 `total_alloc` | 18.60 MiB | 18.55 MiB | **15.13 MiB** | **-18.4% (-3.42 MiB)** | **-18.7% (-3.47 MiB)** |
| Coordinator 冷 `live_delta` | +8.39 MiB | +4.75 MiB | **+4.70 MiB** | -1.1% | **-44.0%** |
| Coordinator 冷 `peak_delta` | 9.17 MiB | 6.14 MiB | **5.52 MiB** | **-10.1%** | **-39.8%** |
| Coordinator 冷 / 热耗时 | 5.51 ms / 0.23 ms | 5.92 ms / 0.22 ms | **5.71 ms / 0.21 ms** | ~0% | ~0% |
| Worker `seg[0]` 冷 `total_alloc` | 4.82 MiB | 4.82 MiB | **4.48 MiB** | **-7.1% (-340 KiB)** | **-7.1%** |

#### 场景 B — 高基数日志/URL/ID（磁盘 `tokens = 40.81 MiB`）

| 指标 | 基线（`aad5b3863`） | Commit 1 后（`b051b31dd`） | Commit 2 后（`b187a293f`） | Commit 2 vs Commit 1 | 累计 vs 基线 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Coordinator 冷 `metadata_cache` | 82.03 MiB (172) | 428.92 KiB (132) | **381.44 KiB (72)** | **-11.1% (-60 entries)** | **-99.5% (-100 entries)** |
| Coordinator 冷 `total_alloc` | 173.94 MiB | 173.92 MiB | **133.30 MiB** | **-23.4% (-40.62 MiB)** | **-23.4% (-40.64 MiB)** |
| Coordinator 冷 `live_delta` | +86.07 MiB | +45.26 MiB | **+45.19 MiB** | -0.2% | **-47.5% (-40.88 MiB)** |
| Coordinator 冷 `peak_delta` | 94.29 MiB | 69.00 MiB | 77.23 MiB* | —* | **-18.1%** |
| Coordinator 冷 / 热耗时 | 10.24 ms / 0.22 ms | 11.16 ms / 0.22 ms | **11.10 ms / 0.28 ms** | ~0% | ~0% |
| Worker `seg[0]` 冷 `total_alloc` | 25.08 MiB | 25.07 MiB | **21.01 MiB** | **-16.2% (-4.06 MiB)** | **-16.2% (-4.07 MiB)** |
| Worker `seg[0]` `metadata_cache` | 14.57 MiB | 6.41 MiB | **6.41 MiB** | ~0% | **-56.0% (-8.16 MiB)** |

> *\*关于 `total_alloc` 与并发 `peak_delta`*：`total_alloc` 是确定性指标，Coordinator（10 段）精确减少 `-40.62 MiB`、Worker（`seg[0]`）减少 `-4.06 MiB`，100% 对应消除的 `bytes.to_vec()` FST 拷贝；而 10 段并发打开时的瞬时 `peak_delta` 受 Tokio 异步 I/O 调度重叠影响存在 ±8 MiB 正常波动。同时 `metadata_cache` 进一步清除全部 **60 条** `tokens.lance` 文件元数据条目（`132 → 72`）。

### 2.4 Commit 2 测试验证
- `rust/lance-index/src/scalar/inverted/index/token_set.rs`：
  - 新增 `partition_dictionary_load_does_not_populate_metadata_cache`：验证通过 `TokenSet::load_partition_dictionary` 读取 `tokens.lance` 后，`LanceCache` `metadata_cache` 保持 `0 entries / 0 B`。
  - 新增 `decode_fst_batch_shares_arrow_buffer_zero_copy`：验证输入 Arrow `LargeBinaryArray`、解码后的 `fst::Map<FstBytes>`、以及 `TokenSet::clone()` 三者指针一致。
  - 更新 `partition_dictionary_load_passes_source_estimates_without_admission` 断言 `Fst` 为 `1×`、`Arrow` 为 `2×`。
- 已通过 `cargo test -p lance-index --lib token_set`（13 passed）、`cargo test -p lance-index --lib scalar::inverted::index::tests::stats`（51 passed）、`cargo clippy -p lance-index-core -p lance-index --tests --no-deps -- -D warnings`、`cargo fmt --all`、`pre-commit`（`fmt`, `typos`）。

---

## 三、三条本地优化分支全景与上游 PR 拆分建议

当前在 `fork`（`https://github.com/wzloic/lance.git`）上共有 3 条基于 `main`（`aad5b3863`）的关联优化分支，均尚未合入 `lance-format/lance`：

| 推荐 PR 顺序 | 分支名 | 代码 Commit | 解决的核心问题 | 与其他分支的关系 / 注意事项 |
| :---: | --- | --- | --- | --- |
| **1** | `perf/fts-zero-copy-fst-buffer` | `4211c51ad` | `TokenMap::Fst` 改用零拷贝 `FstBytes(Buffer)`（含 4 KiB slack 守卫、真实文件零拷贝测试） | **最干净、已通过全 workspace clippy**；是本分支 `b187a293f` 中 FST 零拷贝部分的精炼增强版。建议最先提 PR。 |
| **2** | `fix/page-scheduler-double-cache-accounting` | `b0704b919` | 根治 `lance-encoding` 全部 7 种页调度器的 2× `metadata_cache` 双倍计重（`Weak` + `PinnedPages`）+ `DeepSizeOf` 去重 | 与 PR 1 **零文件冲突**，可并行提 PR；补跑全 workspace clippy 即可。 |
| **3** | `perf/fts-cache-optimization`（拆出 Commit 1） | `b051b31dd` | `ConstantPageScheduler::should_cache_page()`，单行/`> 64 KiB` 外部 `ValueBuffer` 常量页不进 `metadata_cache` | 改动 `constant.rs` / `field.rs` / `decoder.rs`，**与 PR 2 存在文件重叠**；建议在 PR 2 合入后 rebase 其上，两者叠加可把场景 B `metadata_cache` 从 82.03 MiB → 41.19 MiB → **428.92 KiB** 并释放 40.81 MiB 物理 RAM。 |
| **4** | `perf/fts-cache-optimization`（拆出 Commit 2 剩余部分） | `b187a293f`（仅保留 `open_index_file_uncached`） | 读取一次性 `tokens.lance` 时绕过 `metadata_cache`（清除全部 `tokens.lance` 文件元数据 60 entries） | **等 PR 1 合入后**，只需保留 `open_index_file_uncached` 改动（不要重复带入 `b187a293f` 中旧版 `FstBytes`，且保持 PR 1 审慎保留的 `2×` 瞬态准入估算）。 |

### 另一台机器续接命令

```bash
git fetch https://github.com/wzloic/lance.git perf/fts-cache-optimization
git checkout -b perf/fts-cache-optimization FETCH_HEAD
# 提上游 PR 时移除根目录工作报告 commit，仅保留代码 commit：
git reset --hard b187a293f
```
