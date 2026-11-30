# C99 API reference

Header: `usearch/usearch.h`. Every function takes a trailing `usearch_error_t*` and returns a value or status; use the `if (error) goto cleanup` pattern.

## Quickstart

```c
size_t dimensions = 128;
usearch_error_t error = NULL;
usearch_init_options_t opts = {
    .metric_kind = usearch_metric_cos_k,
    .quantization = usearch_scalar_f16_k, // or f32_k, bf16_k, e5m2_k, e4m3_k, e3m2_k, e2m3_k, i8_k, u8_k, b1_k
    .dimensions = dimensions,
    .expansion_add = 0,      // 0 = default
    .expansion_search = 0    // 0 = default
};
usearch_index_t index = usearch_init(&opts, &error);

usearch_reserve(index, 1000, &error);
if (error) goto cleanup;

float vector[dimensions]; // fill with data
usearch_add(index, 42, &vector[0], usearch_scalar_f32_k, &error);

usearch_key_t found_keys[10];
usearch_distance_t found_distances[10];
size_t found_count = usearch_search(
    index, &vector[0], usearch_scalar_f32_k, 10,
    &found_keys[0], &found_distances[0], &error);

cleanup:
    if (error) fprintf(stderr, "Error: %s\n", error);
    if (index) usearch_free(index, &error);
```

## Serialization

```c
usearch_save(index, "index.usearch", &error);
usearch_load(index, "index.usearch", &error);
usearch_view(index, "index.usearch", &error);

size_t bytes = usearch_serialized_length(index, &error);
void* buffer = malloc(bytes);
usearch_save_buffer(index, buffer, bytes, &error);
usearch_load_buffer(index, buffer, bytes, &error);
usearch_view_buffer(index, buffer, bytes, &error);

usearch_init_options_t opts;
usearch_metadata("index.usearch", &opts, &error);
usearch_metadata_buffer(buffer, bytes, &opts, &error);
```

## Metrics

Built-in: `usearch_metric_cos_k`, `usearch_metric_ip_k`, `usearch_metric_l2sq_k`, `usearch_metric_haversine_k`, `usearch_metric_divergence_k`, `usearch_metric_pearson_k`, `usearch_metric_hamming_k`, `usearch_metric_tanimoto_k`, `usearch_metric_sorensen_k`.

User-defined metric (note the `void* state` parameter for callback context):

```c
usearch_distance_t callback(void const* a, void const* b, void* state) { /* ... */ }

void callback_state = NULL;
usearch_change_metric(index, callback, callback_state, usearch_metric_unknown_k, &error);
usearch_change_metric_kind(index, usearch_metric_cos_k, &error); // revert to native
```

## Filtering

```c
int is_odd(usearch_key_t key, void* state) { return key % 2; }

usearch_filtered_search(
    index, &query[0], usearch_scalar_f32_k, 10,
    &is_odd, NULL, // predicate + state
    &found_keys[0], &found_distances[0], &error);
```

## Extract, update, remove

HNSW indexes are not recommended for frequent removals or major distribution shifts; these are for small updates:

```c
float recovered_vector[dimensions];
size_t count_retrieved = usearch_get(index, 42, 1,
    &recovered_vector[0], usearch_scalar_f32_k, &error);

size_t count_renamed = usearch_rename(index, 42, 43, &error);
size_t count_removed = usearch_remove(index, 43, &error);
```

For multi-vector keys (e.g., chunked long documents) request more than one slot in `usearch_get`.

## Exact search

Single pair: `usearch_distance(a, b, scalar_kind, dimensions, metric_kind, &error)`.

Parallel exact batch search with thread-pools and priority queues:

```c
usearch_exact_search(
    &dataset[0][0], dataset_count, dimensions * sizeof(nk_f16_t),
    &queries[0][0], queries_count, dimensions * sizeof(nk_f16_t),
    usearch_scalar_f16_k, top_k, threads,
    &resulting_keys[0][0], sizeof(usearch_key_t) * top_k,
    &resulting_distances[0][0], sizeof(usearch_distance_t) * top_k,
    &error);
```

## Concurrency

The index keeps a pool of thread-local structures (one per logical core by default). Adjust with `usearch_change_threads_add(index, n, &error)` and `usearch_change_threads_search(index, n, &error)`, then build in parallel, e.g. with an OpenMP `parallel for` over `usearch_add`/`usearch_search`.

## Tuning

- `usearch_connectivity(index, &error)` — read-only; connectivity is fixed at construction
- `usearch_change_expansion_add(index, n, &error)` / `usearch_change_expansion_search(index, n, &error)` — higher = better accuracy, more memory and time
- `usearch_hardware_acceleration(index, &error)` — codename of the active SIMD instruction set
- `usearch_memory_usage(index, &error)` — bytes used
