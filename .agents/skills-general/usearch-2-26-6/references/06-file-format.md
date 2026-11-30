# `.usearch` file format

The file format is slated for updates in the 3.0 release (sparse indexes, faster `view` startup). Treat the binary layout as an internal detail unless you must interoperate without the library; always prefer `save`/`load`/`view`/`metadata`/`restore` from a binding.

## Current layout: v2

A dense index file consists of two main parts, in order: an optional **Matrix BLOB** and the **Index BLOB**. The matrix BLOB can also be stored separately (fragmented storage) and is not required to open the file.

### Matrix BLOB

Optionally prepended binary matrix of all vectors, starting with `rows` and `columns` as either 32-bit or 64-bit unsigned integers:

- `rows` — number of vectors in the index
- `columns` — number of bytes in a single vector

### Index BLOB

1. **Metadata** — 64 bytes:
   - 7-byte magic string `usearch` (MIME-type inference)
   - 3-byte version number (`major`, `minor`, `patch`)
   - 1-byte enums for `metric`, `scalar`, `key`, and `compressed_slot` types
   - 8-byte integers: number of present vectors, number of deleted vectors, number of dimensions
   - 1-byte flags for multi-vector support
2. **Levels** — 1-byte integers, one per node, giving the HNSW level each node occupies (used to estimate memory and enable whole-file memory-mapping)
3. **Core** — sequence of nodes, each a contiguous block of bytes, serialized in the same order as the levels block. The core starts with a header of contiguous `uint64_t` fields: `size`, `connectivity`, `connectivity_base`, `max_level`, `entry_slot`, followed by the levels block and the nodes. Node block layout is implementation-specific.

## Upcoming: v3

Designed for compatibility with Apache Arrow arrays — an array of variable-length binary strings with `N` entries:

1. **File header** — metadata.
2. **Offset array** — `N+1` eight-byte unsigned integers; entry `i` is the byte offset of the `i`-th vector, entry `N` is the total file length.
3. **Data chunks** — `N` chunks, each starting with the vector, followed by index system data. A BLOB for entry `i` spans the offsets between consecutive array entries.

Advantages over v2: variable-length support, vectors co-located with proximity graph entries (better memory-mapping and casting to an Arrow array of vectors/strings), and easier reuse of `index_gt` by external storage systems such as databases.

## Practical endpoints per binding

| Operation | Python | Rust | C |
|---|---|---|---|
| Save / load / view (file) | `index.save/load/view(path)` | same | `usearch_save/load/view` |
| Serialized size | — | — | `usearch_serialized_length` |
| Buffer (de)serialization | — | `save_to_buffer` / `load_from_buffer` / `view_from_buffer` | `usearch_save_buffer` / `_load_buffer` / `_view_buffer` |
| Read header of unknown file | `Index.metadata(path)` | `Index::metadata(path)` | `usearch_metadata(path, &opts, &error)` |
| One-shot reopen | `Index.restore(path, view=...)` | `Index::restore(path)` | construct from `usearch_init_options_t` |

Serving a large index with `view` (memory-mapped, no full RAM copy) is the documented cost-optimization path for cloud deployments.
