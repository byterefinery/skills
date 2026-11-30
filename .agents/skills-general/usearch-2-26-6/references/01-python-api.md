# Python API reference

## Serialization endpoints

```py
index.save('index.usearch')
index.load('index.usearch')   # copy the whole index into memory
index.view('index.usearch')   # view from disk without loading in memory

Index.metadata('index.usearch') -> dict | None
Index.restore('index.usearch', view=False) -> Index
```

`Index.restore` reopens a file when the only known fact is its path.

## Batch operations

Adding or querying a batch is identical to the single-vector form; the shape of the tensors differs:

```py
n = 100
keys = np.arange(n)
vectors = np.random.uniform(0, 0.3, (n, index.ndim)).astype(np.float32)

index.add(keys, vectors, threads=..., copy=...)
matches: BatchMatches = index.search(vectors, 10, threads=...)

first_query_matches: Matches = matches[0]
```

- `threads=0` (default) uses all available cores. Workers belong to the call, not a process-wide pool — concurrent calls or multiple indexes can oversubscribe. Use `threads=1` when an outer pool already parallelizes; `OMP_NUM_THREADS` does not control these C++ workers.
- `copy` controls whether the vector is persisted inside the index. If the vector's lifetime is kept elsewhere, the copy can be avoided.
- Unused positions in `BatchMatches` result arrays are filled with sentinel values (signaling `NaN` for float distances). Check `matches.counts` before iterating.

## Quantization & NumKong interop

For types not natively representable in NumPy (`bf16`, `e5m2`, `e4m3`, `e3m2`, `e2m3`), either let USearch quantize internally from `f32` input, or pre-quantize with NumKong and pass raw buffers with an explicit `dtype=`:

```py
import numkong as nk
from usearch.index import Index

vectors_f32 = np.random.rand(1000, 256).astype(np.float32)
keys = np.arange(1000)

# Option 1: USearch quantizes internally
index = Index(ndim=256, metric='cos', dtype='e4m3')
index.add(keys, vectors_f32)

# Option 2: pre-quantize with NumKong, pass raw buffers
vectors_e4m3 = np.asarray(nk.Tensor(vectors_f32).astype('e4m3'))
index2 = Index(ndim=256, metric='cos', dtype='e4m3')
index2.add(keys, vectors_e4m3, dtype='e4m3')
matches = index2.search(vectors_e4m3[:5], 10, dtype='e4m3')
```

## User-defined metrics via JIT

### Numba

Compile a C-compatible function with `@cfunc` and pass its address in a `CompiledMetric`:

```py
from numba import cfunc, types, carray
from usearch.index import CompiledMetric, Index, MetricKind, MetricSignature

ndim = 256

@cfunc(types.float32(types.CPointer(types.float32), types.CPointer(types.float32)))
def inner_product(a, b):
    a_array, b_array = carray(a, ndim), carray(b, ndim)
    c = 0.0
    for i in range(ndim):
        c += a_array[i] * b_array[i]
    return 1 - c

index = Index(ndim=ndim, metric=CompiledMetric(
    pointer=inner_product.address,
    kind=MetricKind.IP,
    signature=MetricSignature.ArrayArray,
))
```

To avoid baking `ndim` into the function, add a `types.uint64` third parameter and use `MetricSignature.ArrayArraySize` instead. `pip install numba`.

### Cppyy / PeachPy

Cppyy (via Cling) can JIT-compile C/C++ source — useful when you want explicit `#pragma unroll` — and pass `cppyy.ll.addressof(function)`. PeachPy emits x86-64 assembly directly and passes `python_function.loader.code_address`. Both produce the same `CompiledMetric(pointer=..., kind=..., signature=...)` shape shown above.

## Tooling

Matrix I/O for the standard k-ANN binary format (`bbin`, `fbin`, `ibin`, `hbin` — two 32-bit ints for rows/columns followed by all scalars):

```py
from usearch.io import load_matrix, save_matrix
vectors = load_matrix('deep1B.fbin')
```

Recall and ranking evaluation:

```py
from usearch.eval import self_recall, relevance, dcg, ndcg, random_vectors

stats = self_recall(index, exact=True)   # exact search attends no index nodes
stats = self_recall(index, exact=False)  # stats.visited_members / computed_distances

matches_approximate = index.search(vectors)
matches_exact = index.search(vectors, exact=True)
relevance_scores = relevance(matches_exact, matches_approximate)
print(dcg(relevance_scores), ndcg(relevance_scores))
```

`random_vectors(index=index)` generates a random query batch shaped for the index.
