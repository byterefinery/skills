# Rust and Go bindings

## Rust

Install: `cargo add usearch`. NumKong is enabled by default for SIMD dynamic dispatch; override with `default-features = false`, or select features explicitly: `features = ["numkong", "openmp", "fp16lib"]`. `openmp` uses the OpenMP runtime (better multi-core small-batch performance on Linux); `fp16lib` emulates half-precision on CPUs without native `f16`.

```rust
use usearch::{new_index, Index, IndexOptions, MetricKind, ScalarKind};

let options = IndexOptions {
    dimensions: 3,
    metric: MetricKind::IP,        // or L2sq, Cos, ...
    quantization: ScalarKind::BF16, // or F32, F16, E5M2, E4M3, E3M2, E2M3, U8, I8, B1
    connectivity: 0,               // 0 = auto
    expansion_add: 0,              // 0 = auto
    expansion_search: 0,           // 0 = auto
};
let index: Index = new_index(&options).unwrap();

index.reserve(10).unwrap();
index.add(42, &[0.2f32, 0.1, 0.2]).unwrap();
let results = index.search(&[0.2f32, 0.1, 0.2], 10).unwrap();
// results.keys, results.distances
```

### Serialization

`index.save("index.usearch")` / `load` / `view` (memory-map). Buffer variants: `save_to_buffer`, `load_from_buffer`, `unsafe view_from_buffer`. Reopen an unknown file with `Index::metadata(path)` (returns `dimensions`, `metric`, `quantization`) or one-shot `Index::restore(path)`; `Index::restore_view` and `Index::restore_from_buffer` are the mmap/in-memory counterparts.

### Custom metrics and filtering

Pass a boxed closure to `change_metric`, or revert with `change_metric_kind`:

```rust
let weighted_distance = Box::new(move |a: *const f32, b: *const f32| unsafe {
    // compute a weighted composite similarity, return 1 - similarity
    0.0f32
});
index.change_metric(weighted_distance);
index.change_metric_kind(MetricKind::Cos);
```

Predicate filtering runs during traversal: `index.filtered_search(&query, 10, |key| key % 2 == 1).unwrap()`.

### Scalar types

Native `f32`/`f64`/`i8`; beyond that the crate provides `usearch::f16` (transparent `i16` wrapper — `unsafe`-cast IEEE 754 half data from the `half` crate) and `b1x8` packed bit-vectors. An index with `quantization: ScalarKind::B1` accepts floating-point vectors and quantizes positives to `1`.

### Tuning

`index.change_expansion_add(32)` / `change_expansion_search(32)`, `index.hardware_acceleration()` (SIMD codename), `index.memory_usage()` (bytes).

## Go

The Go module wraps the C library, so install the native `usearch_c` first:

- Linux — `.deb` from the releases page: `wget .../usearch_linux_<arch>_<version>.deb && dpkg -i ...`
- macOS — zip from releases; move `libusearch_c.dylib` to `/usr/local/lib` and `usearch.h` to `/usr/local/include`
- Windows — run `winlibinstaller.bat` from the main repo next to the code that calls `go run`

Then `go get github.com/unum-cloud/usearch/golang`.

```go
import usearch "github.com/unum-cloud/usearch/golang"

conf := usearch.DefaultConfig(uint(vectorSize))
conf.Quantization = usearch.F32 // or BF16, F16, E5M2, E4M3, E3M2, E2M3, I8, U8, B1
index, err := usearch.NewIndex(conf)
defer index.Destroy()

index.Reserve(uint(vectorsCount))                  // always before the first write
_ = index.ChangeThreadsAdd(uint(runtime.NumCPU()))
_ = index.ChangeThreadsSearch(uint(runtime.NumCPU()))

index.Add(usearch.Key(i), []float32{...})
keys, distances, err := index.Search([]float32{0.0, 1.0, 2.0}, 3)
```

Serialization: `index.Save("index.usearch")`, `index.Load(...)`, `index.View(...)`.
