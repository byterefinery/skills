---
name: usearch-2-26-6
description: Build, query, and serialize approximate nearest neighbor (HNSW) vector indexes with USearch 2.26.6, a single-file C++11 similarity search and clustering engine with bindings for Python, C++, C, Rust, Go, JavaScript, Java, Swift, Objective-C, and C#. Covers index creation, metrics (cos, l2sq, ip, haversine, tanimoto, user-defined via JIT), quantization (bf16, f16, e5m2, i8, b1), disk views, batch operations, filtering predicates, clustering, and joins. Use when adding vector similarity search, embedding storage, or .usearch file format handling to an application.
license: Apache-2.0
compatibility: C++11 compiler for the header-only core. Python 3 with numpy for the Python bindings; Rust via cargo; Go via the native usearch_c library; Node.js via npm; Java via fat-JAR from releases; Swift and Objective-C via Swift Package Manager; C# via NuGet.
metadata:
  tags:
    - vector-search
    - hnsw
    - embeddings
---

# usearch 2.26.6

## Overview

USearch is a single-file C++11 HNSW similarity search and clustering engine. It is SIMD-optimized (via the bundled NumKong kernels), accepts arbitrary user-defined metrics, stores vectors in quantized formats, and addresses 4B+ entries with a custom `uint40_t` neighbor type. All ten language bindings share one `.usearch` file format and the same index structure, so an index built in one language can be opened in another. It is used by ClickHouse, DuckDB, Chroma, LangChain, and Sentence-Transformers.

Key capabilities:

- Add/search/remove vectors, with thread-safe concurrent `add`
- Save to a file, load into RAM, or `view` from disk via memory-mapping (no full RAM copy)
- Quantized storage — `bf16`, `f16`, `e5m2`, `e4m3`, `e3m2`, `e2m3`, `u8`, `i8`, `b1` — with automatic up/down-casting on `add`/`search`
- Exact brute-force search as a built-in alternative to the index
- Filter predicates applied during graph traversal (C, C++, Rust, Go)
- Post-construction clustering and sub-clustering; semantic joins (Python, C++)
- Multi-index parallel lookup via `Indexes` (Python)

## Installation

| Language | Install |
|---|---|
| Python | `pip install usearch` |
| C++ | Copy `include/usearch/*` headers into the project, or CMake `FetchContent` of the repo |
| C | Build with CMake, or use precompiled binaries from the releases page |
| Rust | `cargo add usearch` |
| Go | `go get github.com/unum-cloud/usearch/golang`, plus the native lib (Linux `.deb`, macOS zip, or `winlibinstaller.bat` from releases) |
| JavaScript | `npm install usearch` |
| Java | Fat-JAR from GitHub releases via Gradle (Maven Central publishing is deprecated) |
| Swift / Objective-C | Swift Package Manager, package `unum-cloud/USearch` |
| C# | `dotnet add package Cloud.Unum.USearch` |

## Usage

### Python quickstart

```py
import numpy as np
from usearch.index import Index

index = Index(
    ndim=3,                # number of dimensions in input vectors
    metric='cos',          # 'l2sq', 'ip', 'haversine', ...; default 'cos'
    dtype='bf16',          # 'f64' .. 'b1'; default None (hardware-dependent)
    connectivity=16,       # neighbors per graph node
    expansion_add=128,     # controls recall of indexing
    expansion_search=64,   # controls quality of search
    multi=False,           # allow multiple vectors per key
)
vector = np.array([0.2, 0.6, 0.4])
index.add(42, vector)
matches = index.search(vector, 10)
assert matches[0].key == 42
assert matches[0].distance <= 0.001
assert np.allclose(index[42], vector, atol=0.1)  # tolerance needed with quantization
```

### Metrics

Built-in metrics return **distances** — a smaller `Match.distance` means closer. `cos` (Python default) is `1 - a·b/(|a||b|)`; `ip` is `1 - a·b`, which matches `cos` only for unit-length vectors and turns negative once `a·b > 1`; `l2sq` is `Σ (aᵢ - bᵢ)²` without the square root. Also built in: `haversine` (great-circle, GIS), `pearson`, `divergence` (Jensen–Shannon), and bit-level `hamming`, `tanimoto`, `sorensen`, `jaccard` (genomics/chemistry fingerprints). Arbitrary user-defined metrics can be JIT-compiled with Numba, Cppyy, or PeachPy in Python, or written natively in C, C++, Rust, and Go.

### Quantization

| dtype | Bits | Best for |
|---|---:|---|
| `f64` | 64 | Maximum precision |
| `f32` | 32 | Default NumPy type |
| `bf16` | 16 | Recommended default on modern CPUs |
| `f16` | 16 | Widely supported half-precision |
| `e5m2` / `e4m3` | 8 | Float8, wider range / higher precision |
| `e3m2` / `e2m3` | 6 (padded to 8) | Float6, MX-compatible |
| `i8` / `u8` | 8 | Cosine-like metrics only |
| `b1` | 1 | Binary metrics only (Jaccard, Hamming, Tanimoto) |

`add` and `search` automatically down-cast or up-cast between the input type and the index storage type. Check `index.hardware_acceleration` for the active SIMD level (e.g., `sapphire`, `ice`).

### Serialization

```py
index.save("index.usearch")      # to a file
index.load("index.usearch")      # copy whole index into memory
index.view("index.usearch")      # memory-map from disk, no RAM copy
Index.metadata("index.usearch")  # -> dict describing the index
Index.restore("index.usearch", view=False)  # reopen without knowing how it was built
```

All bindings expose the same `save`/`load`/`view` trio; most also serialize to in-memory buffers and read the header (`metadata`/`restore`) so an unknown file can be reopened.

### Exact search

Passing `exact=True` bypasses the index and runs a SIMD brute-force search over the dataset:

```py
from usearch.index import search, MetricKind
matches = search(vectors, vector, 50, MetricKind.L2sq, exact=True)
```

### Filtering, clustering, joins (Python)

```py
clustering = index.cluster(min_count=10, max_count=15)
centroid_keys, sizes = clustering.centroids_popularity
first_members = clustering.members_of(centroid_keys[0])
sub_clustering = clustering.subcluster(min_count=..., max_count=...)

pairs: dict = index_a.join(index_b, max_proposals=0, exact=False)
```

Filter predicates are applied during graph traversal in the C, C++, Rust, and Go bindings (e.g., Rust `index.filtered_search(&query, 10, |key| key % 2 == 1)`). Multi-index lookups use `Indexes(indexes=[...], paths=[...], view=False, threads=0)`.

## Gotchas

- **Distances, not similarities** — smaller is closer. `ip` returns `1 - a·b`, so it goes negative for `a·b > 1` and only equals cosine distance for unit vectors.
- **Quantization limits** — `i8` is valid only for cosine-like metrics (vectors are normalized then scaled to [-127, 127]); `b1` only for binary metrics. When quantized, get-like functions cannot recover the original data — keep originals elsewhere if needed.
- **Batch results are padded** — `BatchMatches` fills unused positions with sentinel values (signaling `NaN` for float distances); always check `matches.counts` before iterating.
- **Thread workers are per-call** — `threads=0` (default) uses all cores, and workers belong to each call, not a process-wide pool. Concurrent calls or multiple indexes can oversubscribe the machine; `OMP_NUM_THREADS` does not control these C++ workers. Use `threads=1` under an outer worker pool.
- **HNSW dislikes frequent removals** — removals and large distribution shifts degrade the index; use remove/rename for small updates only.
- **JavaScript keys are `BigInt`** — write `42n`, not `42`; results come back as `BigUint64Array`.
- **Go requires `Reserve` before the first write**, and the native `usearch_c` library must be installed per OS.
- **C has an explicit error contract** — every call takes a `usearch_error_t*`; use the `if (error) goto cleanup` pattern and `usearch_free` at the end.
- **C++ has no exceptions** — operations return result objects; check with `try_reserve`, or convert `add`/`search` results to `bool`.
- **Java is not on Maven Central** — use the fat-JAR from GitHub releases via Gradle `flatDir`.
- **File format v2 will change** — the current `.usearch` layout is slated for a v3 rewrite (Apache Arrow-compatible, sparse index support); do not treat the binary format as a stable cross-version API.
- **`connectivity` is fixed at construction** in the C API (and structurally in most bindings); `expansion_add`/`expansion_search` can be changed after creation.

## References

- [01-python-api](references/01-python-api.md) — Python bindings in depth: batch ops, quantization & NumKong interop, JIT custom metrics, eval and matrix I/O tooling
- [02-c-api](references/02-c-api.md) — C99 API: error handling pattern, buffer serialization, exact batch search, concurrency, tuning
- [03-cpp-api](references/03-cpp-api.md) — C++11 API: metric types, executors and OpenMP, no-exception error handling, C++ clustering
- [04-rust-go](references/04-rust-go.md) — Rust crate (features, custom metrics, `f16`/`b1x8` types) and Go bindings
- [05-other-bindings](references/05-other-bindings.md) — JavaScript, Java, Swift, Objective-C, C# bindings
- [06-file-format](references/06-file-format.md) — `.usearch` file format v2 layout, v3 plan, serialization endpoints
