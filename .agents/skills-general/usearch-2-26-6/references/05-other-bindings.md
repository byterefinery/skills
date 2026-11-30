# JavaScript, Java, Swift, Objective-C, C# bindings

## JavaScript (Node.js)

`npm install usearch`. A browser build (Emscripten) is documented in the repo's `wasm/README.md`.

```js
const usearch = require('usearch');
const index = new usearch.Index({ metric: 'l2sq', connectivity: 16, dimensions: 3 });
index.add(42n, new Float32Array([0.2, 0.6, 0.4]));  // keys are BigInt
const results = index.search(new Float32Array([0.2, 0.6, 0.4]), 10);
// results.keys: BigUint64Array, results.distances: Float32Array
index.remove(42n);
```

- Config options: `dimensions`, `metric`, `quantization` (`f32`, `bf16`, `f16`, `e5m2`, `e4m3`, `e3m2`, `e2m3`, `u8`, `i8`, `b1`), `connectivity`, `expansion_add`, `expansion_search`, `multi`.
- Batch ops: pass flattened `TypedArray`s (preferred over arrays of arrays) — `index.add(new BigUint64Array([15n, 16n]), new Float32Array([10, 20, 10, 25]))`; a third `threads_count` argument (0 = auto) enables multi-threaded batches. Batch results: `batchResults.get(0)`.
- Introspection: `index.dimensions()`, `index.contains(42n)`, `index.count(42n)`.
- Serialization: `index.save('index.usearch')` / `load` / `view`.

## Java

Maven Central publishing is deprecated; the supported path is the fat-JAR (Linux, Windows, macOS, Android) downloaded from GitHub releases, wired into Gradle with a `flatDir { dirs 'lib' }` repository and a download task: `https://github.com/unum-cloud/USearch/releases/download/v<version>/usearch-<version>.jar`.

```java
try (Index index = new Index.Config()
        .metric(Index.Metric.COSINE)          // or "cos"
        .quantization(Index.Quantization.FLOAT32) // or "f32"
        .dimensions(3)
        .capacity(100)
        .build()) {
    index.add(42L, new float[]{0.1f, 0.2f, 0.3f});
    long[] keys = index.search(new float[]{0.1f, 0.2f, 0.3f}, 10);
}
```

- Serialization: `index.save("index.usearch")` / `load` / `view`.
- Extract/update: `index.get(42L)`, `index.getInto(42L, buffer)` (memory-efficient retrieval into a preallocated `double[]`/`byte[]`), `index.remove(42L)`, `index.rename(43L, 42L)`.
- Metadata: `index.size()`, `capacity()`, `dimensions()`, `connectivity()`.
- Quantization: any of `f64`, `f32`, `bf16`, `f16`, `e5m2`, `e4m3`, `e3m2`, `e2m3`, `i8`, `b1` via the builder; keys are `long`.
- Batch: automatically detected when a vector array holds several concatenated vectors — `index.add(100L, batchVectors)` for 3 vectors of dim 2 adds keys 100, 101, 102.
- The index is thread-safe for concurrent add/search from a thread pool.

## Swift

Swift Package Manager: `.package(url: "https://github.com/unum-cloud/USearch", .upToNextMajor(from: "2.0.0"))`.

```swift
let index = try USearchIndex.make(metric: .cos, dimensions: 3, connectivity: 8)
let vectorA: [Float32] = [0.3, 0.5, 1.2]
try index.add(key: 42, vector: vectorA)
let results = try index.search(vector: vectorA, count: 10)
let retrieved: [[Float]]? = try index.get(key: 42)
```

- `Float32` and `Float64` are always supported; `Float16` support depends on OS and hardware.
- Housekeeping: `index.count`, `index.isEmpty`, `index.remove(key: 42)`, `index.rename(from: 42, to: 52)`, `index.contains(key: 52)`, `index.clear()`.

## Objective-C

Same SPM package, or manually copy `objc/include/USearchIndex.h`, `objc/USearchIndex.m`, and the three `include/usearch/*.hpp` headers.

```objc
USearchIndex *index = [USearchIndex make:USearchMetricIP
                              dimensions:3
                            connectivity:10
                            quantization:USearchScalarF32];
[index reserve:10];
[index addFloat:42 vector:floatVector];
[index searchSingle:(Float32 const *)query count:5 keys:keys distances:distances];
```

Typed add/search variants exist for other scalar kinds (e.g., `addDouble:vector:` casts to `f32`; `addHalf:vector:` for half-precision). Serialization: `[index save:@"..."]`, `[index load:@"..."]`, `[index view:@"..."]`.

## C#

`dotnet add package Cloud.Unum.USearch`.

```csharp
using Cloud.Unum.USearch;

using var index = new USearchIndex(
    metricKind: MetricKind.Cos,
    quantization: ScalarKind.Float32, // or Float64, BFloat16, Float16, E5M2, E4M3, E3M2, E2M3, Int8, U8, Bits1
    dimensions: 3,
    connectivity: 16,
    expansionAdd: 128,
    expansionSearch: 64
);
index.Add(42, vector);
int matches = index.Search(vector, 10, out ulong[] keys, out float[] distances);
```

- Serialization: `index.Save("index.usearch")`; reopen with `new USearchIndex("index.usearch")`, or `new USearchIndex("index.usearch", view: true)` for a disk view.
- Introspection: `index.Size()`, `index.Dimensions()`, `index.Connectivity()`, `index.Contains(42)`.
- Batch: `index.Add(ulong[] keys, float[][] vectors)`; a single query can be searched from a batch with `index.Search(vectors[0], 10, out ...)`.
