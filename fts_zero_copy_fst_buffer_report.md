# FTS `TokenSet` 零拷贝 Arrow `Buffer` 底层优化方案与实测报告

- **分支**：`perf/fts-zero-copy-fst-buffer`
- **代码 Commit**：`4211c51ad`（基于 `main` `aad5b3863`，`lance 17.0.0-beta.4`）
- **改动范围**：仅 1 个文件 `rust/lance-index/src/scalar/inverted/index/token_set.rs`（`+350 / -29` 行）
- **上游合入状态**：**尚未合入 Lance 社区**，但代码、单测、全 workspace `clippy` 与 `cargo doc` 均已验证通过，可直接发起独立 PR。

---

## 一、问题背景与优化目标

在 Lance FTS 倒排索引中，每个 segment/partition 的词典文件 `tokens.lance` 以单行 `LargeBinary`（`_token_fst_bytes`）存储序列化后的 `fst::Map` 字节流。此前 `TokenMap::Fst` 内部定义为 `fst::Map<Vec<u8>>`，导致以下 4 条高频路径反复对整份多 MiB FST 载荷做全量深拷贝：

1. **普通 FST 解码（`TokenSet::decode_fst_batch`）**：从 Arrow `LargeBinaryArray` 读取出 FST 后，执行 `bytes.to_vec()` 将整个 FST 字节流复制进新的 `Vec<u8>`。
2. **准入控制路径 FST 加载（`TokenSet::load_admitted_fst`）**：通过 `IndexBinaryReader` 读取到 `bytes::Bytes` 后，同样执行 `payload.to_vec()` 全量拷贝。
3. **`TokenSet::clone()`**：每次 clone 都是 `O(N)` 整块 `Vec<u8>` 深拷贝，而非 `O(1)` 引用计数加一。
4. **写出 FST Batch（`fst_token_batch`）**：通过 `LargeBinaryBuilder::append_value` 重新拷贝整份字节流构造 `LargeBinaryArray`。

在高基数日志/URL/ID 场景下（100 万行 × 10 segments，`tokens.lance` 共 `40.81 MiB`），仅 `fts_global_statistics()` 一次冷加载就会额外产生 **~40.8 MiB** 的瞬时堆分配与内存拷贝。

---

## 二、优化方案设计

引入 crate 内部零成本包装类型 `FstBytes(arrow::buffer::Buffer)` 实现 `AsRef<[u8]>`，将 `TokenMap::Fst(fst::Map<Vec<u8>>)` 替换为 `TokenMap::Fst(fst::Map<FstBytes>)`，在**不改动磁盘格式、缓存准入策略或任何 `lance` 公开 API** 的前提下，打通 4 条路径的零拷贝：

1. **`TokenSet::decode_fst_batch` 零拷贝共享 + 安全守卫**：
   - 当输入 `LargeBinaryArray` 的底层值 `Buffer` 紧密对应单行 FST 数据时，直接 `values.clone()`（O(1) 引用计数共享）。
   - **防大块内存钉死（Pinning）守卫**：定义 `MAX_SHARED_FST_BUFFER_SLACK_BYTES = 4096`（4 KiB，覆盖 Arrow 64-byte 对齐与少量填充）。如果底层 `Buffer` 来自多行 batch 的切片，或额外空闲容量超过 `4096 B`，则主动回退为仅拷贝 `start..end` 切片，避免把无关行或过量预分配容量长期钉死在 `index_cache` 中。
2. **`TokenSet::load_admitted_fst` 零拷贝转换**：
   - `IndexBinaryReader` 直读路径直接 `Buffer::from(payload)` 零拷贝封装 `bytes::Bytes`，不再 `payload.to_vec()`。
   - Batch 回退路径严格保持“先准入、后分配”顺序（先 `reserve_fst`，再 `extract_fst_buffer`），满足条件时同样零拷贝共享 Arrow `Buffer`。
3. **`TokenSet::clone()` 变为 `O(1)`**：
   - 底层 `arrow::buffer::Buffer::clone()` 仅原子递增引用计数，零字节拷贝。
4. **`fst_token_batch` 零拷贝建列**：
   - 直接通过 `LargeBinaryArray::try_new(OffsetBuffer::from_lengths([bytes.len()]), bytes, None)` 复用现有 `Buffer`，替代 `LargeBinaryBuilder::append_value`。

### 范围与刻意保持不变的设计边界
- `TokenMap` 为 `lance-index` 内部类型（`TokenSet::tokens` 为 `pub(super)`，`TokenSet::token_map` 为 `pub(crate)`），无公开 API 破坏性变更。
- `load_partition_dictionary` 中针对 `TokenSetFormat::Fst` 的 `2 * payload_bytes` 准入估算**刻意保持不变**：因为在解码 `ConstantLayout` 的 `tokens.lance` 页时，`decode_scalar_from_value_buffer` 瞬态仍会同时持有原始页字节切片和解码后的 Arrow buffer。

---

## 三、实测对比数据

**测试环境**：Apple M1 Pro，macOS（`Darwin 23.6.0 arm64`），`rustc 1.98.1`，`--release`（`opt-level = 3`, `lto = false`），使用包装 `System` 的全局 `TrackingAlloc`（`#[global_allocator]`）做精确堆分配统计。对比基线为 `main`（`aad5b3863`）vs 本分支（`4211c51ad`）。

### 3.1 `TokenSet` 核心操作微基准（15 轮迭代 p50）

测试单行紧凑 Arrow `LargeBinaryArray` 的 `decode_fst_batch`、`10× TokenSet::clone()` 以及 `TokenSet::to_batch(TokenSetFormat::Fst)`：

| 词表规模（FST 体积） | 操作项 | `main` (`aad5b3863`) | 优化后 (`4211c51ad`) | 变化 |
| --- | --- | ---: | ---: | ---: |
| **250k tokens（4.58 MiB）** | `decode_fst_batch` 耗时 (p50) | 370.9 µs | **0.3 µs** | **-99.9%（快 1,236×）** |
| | `decode_fst_batch` 峰值 / 总分配 | 4.58 MiB / 4.58 MiB | **112 B / 112 B** | **-4.58 MiB (-100%)** |
| | `10× TokenSet::clone()` 耗时 (p50) | 4,287.6 µs | **0.1 µs** | **-100.0%** |
| | `10× TokenSet::clone()` 存活 / 总分配 | 45.83 MiB / 45.83 MiB | **800 B / 800 B** | **-45.83 MiB (-100%)** |
| | `TokenSet::to_batch(Fst)` 耗时 (p50) | 370.6 µs | **0.5 µs** | **-99.9%（快 741×）** |
| | `TokenSet::to_batch(Fst)` 峰值 / 总分配 | 4.58 MiB / 4.58 MiB | **1.13 KiB / 1.65 KiB** | **-4.58 MiB (-100%)** |
| **1M tokens（18.29 MiB）** | `decode_fst_batch` 耗时 (p50) | 1,524.2 µs | **0.3 µs** | **-99.98%（快 5,080×）** |
| | `decode_fst_batch` 峰值 / 总分配 | 18.29 MiB / 18.29 MiB | **112 B / 112 B** | **-18.29 MiB (-100%)** |
| | `10× TokenSet::clone()` 耗时 (p50) | 16,998.8 µs | **0.1 µs** | **-100.0%** |
| | `10× TokenSet::clone()` 存活 / 总分配 | 182.92 MiB / 182.92 MiB | **800 B / 800 B** | **-182.92 MiB (-100%)** |
| | `TokenSet::to_batch(Fst)` 耗时 (p50) | 1,683.7 µs | **0.5 µs** | **-99.97%（快 3,367×）** |
| | `TokenSet::to_batch(Fst)` 峰值 / 总分配 | 18.29 MiB / 18.29 MiB | **1.13 KiB / 1.65 KiB** | **-18.29 MiB (-100%)** |

### 3.2 端到端 100 万行 × 10 Committed FTS Segments 基准（3 轮中位数）

数据集：1,000,000 行切分为 10 个 committed inverted index segments（每段 100k 行，`with_position = true`），调用官方 `Scanner::fts_global_statistics()`（冷开全 10 段）与 `CheckedIndexedBm25::search_indexed_segments`（冷开 1 段）：

| 场景（磁盘 `tokens.lance` 总计） | 路径 | 指标 | `main` (`aad5b3863`) | 优化后 (`4211c51ad`) | 变化 |
| --- | --- | --- | ---: | ---: | ---: |
| **场景 A：自然语言**（100k 词表，15 词/行；`tokens` = 3.63 MiB） | Coordinator 冷 `fts_global_statistics()`（10 segs） | 累计堆分配（Total alloc） | 18.60 MiB | **14.96 MiB** | **-3.64 MiB (-19.6%)** |
| | | 冷加载墙钟耗时 | 4.62 ms | **4.11 ms** | **-11.0%（快 1.12×）** |
| | Worker 冷 `CheckedIndexedBm25`（1 seg） | 累计堆分配（Total alloc） | 4.82 MiB | **4.46 MiB** | **-0.36 MiB (-7.5%)** |
| **场景 B：高基数日志/URL/ID**（百万级唯一 token；`tokens` = 40.81 MiB） | Coordinator 冷 `fts_global_statistics()`（10 segs） | 累计堆分配（Total alloc） | 173.96 MiB | **133.14 MiB** | **-40.82 MiB (-23.5%)** |
| | | 冷加载墙钟耗时 | 11.17 ms | **9.20 ms** | **-17.6%（快 1.21×）** |
| | Worker 冷 `CheckedIndexedBm25`（1 seg） | 累计堆分配（Total alloc） | 25.07 MiB | **20.98 MiB** | **-4.09 MiB (-16.3%)** |

> 注：常驻 `index_cache` / `metadata_cache` 容量与淘汰策略不变（缓存的仍是同一份 FST 字节，只是加载与 clone 过程消除全量拷贝）。

---

## 四、测试与校验记录

在 `rust/lance-index/src/scalar/inverted/index/token_set.rs` 中新增 4 组针对性单元测试：
- `decode_fst_batch_shares_arrow_buffer_zero_copy`：验证单行 Arrow `LargeBinaryArray` → `decode_fst_batch` → `TokenSet::clone()` → `to_batch(TokenSetFormat::Fst)` 全链路底层指针完全一致。
- `decode_fst_batch_shares_buffer_from_lance_file`（覆盖 `V2_0` 默认、`V2_1` 默认、`V2_1` miniblock）：通过 `LanceIndexStore` 真实落盘与回读 `tokens.lance`，断言解码后与 Arrow value buffer 指针一致。
- `decode_fst_batch_copies_when_sliced_from_multi_row_batch`：验证多行 batch 切片会回退为独立拷贝，避免钉死无关行内存。
- `decode_fst_batch_copies_when_backing_buffer_has_excess_capacity`：验证超出 `MAX_SHARED_FST_BUFFER_SLACK_BYTES`（4 KiB）冗余容量的 buffer 会回退为紧凑拷贝。

本地全量验证结果：
- `cargo test -p lance-index --lib scalar::inverted` — **2,005 passed, 0 failed**（含全部 17 个 `token_set` 测试，耗时 0.06s）
- `cargo fmt --all` — 通过
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps -p lance-index` — 0 warnings
- `cargo clippy --all --tests --benches -- -D warnings` — **全 workspace 0 warnings**
- `pre-commit`（`fmt`, `typos`）— 已在 commit `4211c51ad` 通过

---

## 五、上游 PR 描述草稿与多分支协作说明

### 5.1 与另外两条本地优化分支的关系
- **`perf/fts-zero-copy-fst-buffer`（本分支，`4211c51ad`）**：**最独立、已跑完全 workspace clippy，推荐第一个向上游提 PR**。它是 `perf/fts-cache-optimization` 中 Commit 2（`b187a293f`）零拷贝 FST 部分的独立精炼增强版（补齐了 4 KiB slack 守卫、真实 `tokens.lance` 文件零拷贝单测、以及 `2×` 瞬态准入估算说明）。
- **`fix/page-scheduler-double-cache-accounting`（`b0704b919`）**：根治 `lance-encoding` 全部 7 种 `StructuralPageScheduler` 的 2× `metadata_cache` 双倍计重，与本分支零文件冲突，可并行独立提 PR。
- **`perf/fts-cache-optimization`（`b051b31dd` + `b187a293f`）**：包含 `ConstantPageScheduler::should_cache_page()`（跳过单行/大常量页缓存）与 `open_index_file_uncached()`（读一次性 `tokens.lance` 绕过 `metadata_cache`）。等本分支合入后，`b187a293f` 只需保留 `open_index_file_uncached()` 部分即可。

### 5.2 另一台机器提上游 PR 步骤
```bash
git fetch https://github.com/wzloic/lance.git perf/fts-zero-copy-fst-buffer
git checkout -b perf/fts-zero-copy-fst-buffer FETCH_HEAD
# 提上游 PR 前移除根目录的工作报告 commit（仅保留 4211c51ad 代码 commit）：
git reset --hard 4211c51ad
```

### 5.3 可直接复用的英文 PR Title & Summary

**PR Title**:
```text
perf(fts): zero-copy Arrow Buffer backing for FST TokenSet
```

**PR Summary**:
- Replace `fst::Map<Vec<u8>>` in `TokenMap::Fst` with `fst::Map<FstBytes>` wrapping refcounted `arrow::buffer::Buffer`.
- Zero-copy share one-row Arrow `LargeBinaryArray` value buffers in `decode_fst_batch` (with `MAX_SHARED_FST_BUFFER_SLACK_BYTES = 4096` and multi-row slice fallback guards), zero-copy wrap `bytes::Bytes` in `load_admitted_fst`, make `TokenSet::clone()` O(1), and construct `fst_token_batch` without copying through `LargeBinaryBuilder`.
- Benchmarks (Apple M1 Pro, `--release`, `TrackingAlloc`): 1M-token FST `decode_fst_batch` `1,524 µs → 0.3 µs` (`-18.29 MiB` alloc); 1M-row × 10-segment high-cardinality cold `fts_global_statistics()` total heap alloc `173.96 MiB → 133.14 MiB` (`-40.82 MiB / -23.5%`), cold latency `11.17 ms → 9.20 ms` (`-17.6%`).
