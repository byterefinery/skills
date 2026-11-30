# C++11 API reference

Headers: `usearch/index.hpp`, `usearch/index_dense.hpp`, `usearch/index_plugins.hpp`. Install by copying `include/usearch/*` into the project, or:

```cmake
FetchContent_Declare(usearch GIT_REPOSITORY https://github.com/unum-cloud/USearch.git)
FetchContent_MakeAvailable(usearch)
```

## Quickstart

The high-level interface covers most use cases: `reserve()`, `add()`, `search()`, `size()`, `capacity()`, `save()`, `load()`, `view()`.

```cpp
#include <usearch/index.hpp>
#include <usearch/index_dense.hpp>
using namespace unum::usearch;

metric_punned_t metric(3, metric_kind_t::l2sq_k, scalar_kind_t::f32_k);
index_dense_t index = index_dense_t::make(metric);
float vec[3] = {0.1, 0.3, 0.2};
index.reserve(10);
index.add(42, &vec[0]);
auto results = index.search(&vec[0], 5);
// results[i].member.key, results[i].member.vector, results[i].distance
```

For more than 4 Billion entries use `index_dense_big_t`, or instantiate `index_dense_gt<vector_key_t, internal_id_t>` directly. `add` is thread-safe and has overloads for different vector types (e.g., `double[]`, `_Float16[]`) that cast under the hood; the same applies to `search`, `get`, `cluster`, and `distance_between`.

## Error handling

USearch does not use exceptions (they corrupt concurrent data-structures and misfire near memory limits). Operations return result objects:

```cpp
bool success = (bool)index.try_reserve(10); // recommended over reserve()
success = (bool)index.add(42, &vec[0]);     // add_result_t
success = (bool)index.search(&vec[0], 5);   // search_result_t
```

## Serialization

`index.save("index.usearch")`, `index.load(...)` (copy from disk), `index.view(...)` (memory-map).

## Multi-threading

Instead of an internal thread pool, USearch focuses on `add()` thread safety; at init it allocates temporary memory for all cores.

```cpp
executor_default_t executor(std::thread::hardware_concurrency() * 4);
index.reserve(index_limits_t {vectors.size(), executor.size()});
executor.fixed(vectors.size(), [&](std::size_t thread, std::size_t task) {
    index.add(task, vectors[task].data(), index_update_config_t { .thread = thread });
});
```

Provided executors: `executor_default_t`, `executor_openmp_t` (OpenMP), `executor_stl_t` (`std::thread`), `dummy_executor_t` (sequential). A plain OpenMP `#pragma omp parallel for` over `index.add(key, span_t{vector, dims})` also works.

## Metrics

`metric_cos_gt<scalar_t>`, `metric_ip_gt<scalar_t>`, `metric_l2sq_gt<scalar_t>`, `metric_jaccard_gt<scalar_t>`, `metric_hamming_gt<scalar_t>`, `metric_tanimoto_gt<scalar_t>`, `metric_sorensen_gt<scalar_t>`, `metric_pearson_gt<scalar_t>`, `metric_haversine_gt<scalar_t>`, `metric_divergence_gt<scalar_t>`. For common types a NumKong backend is triggered automatically. For anything else implement the function yourself and wrap it in a `metric_punned_t` — the trivial (non-`std::function`) alternative used throughout the API.

## Clustering

Map one external vector onto the index (second argument is the HNSW graph level; `0` means every level except the bottom):

```cpp
cluster_result_t result = index.cluster(&vector, index.max_level() / 2);
```

Split the whole index into clusters with an iterator range and a config struct (auto-tunes the level, merges clusters that are too small, returns the final count):

```cpp
index_dense_clustering_config_t config;
config.min_clusters = 1000;
config.max_clusters = 2000;
config.mode = index_dense_clustering_config_t::merge_smallest_k;

clustering_result_t result = cluster(
        queries_begin, queries_end,
        config,
        &cluster_centroids_keys, &distances_to_cluster_centroids,
        thread_pool, progress_bar);
```

`executor` and `progress` are optional. The result supports iterative deepening into a specific cluster.

## Low-level interface

```cpp
template <typename distance_at = default_distance_t,              // float
          typename key_at = default_key_t,                        // int64_t
          typename compressed_slot_at = default_slot_t,           // uint32_t or uint40_t
          typename dynamic_allocator_at = std::allocator<byte_t>,
          typename tape_allocator_at = dynamic_allocator_at>
class index_gt;
```
