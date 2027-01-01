# `pmtiles` — Pure Blood Protomaps PMTiles v3 Binary Map Tile Archive Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/pmtiles/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/pmtiles/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/pmtiles@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/pmtiles/](https://blood-libs.github.io/pmtiles/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.765 ms | 0.815 ms | **Blood 1.07× faster** |
| WASM32 `Oz` gz | 4.1 KiB | 12.5 KiB | -67% |
| Native ELF / RSS | 151.4 KiB / 1964 KiB | 310.7 KiB / 2276 KiB | -51% ELF |
| LLVM Tests | 30/30 passed (1.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, pure Blood **Protomaps PMTiles v3** binary map tile archive codec — Hilbert curve
TileId bijection, 127-byte canonical header parser & serializer, LEB128 varint columnar directory
codec with O(log N) binary search and zero-allocation streaming/lookup, pure Blood RFC 1952 GZIP /
RFC 1951 DEFLATE / Zstd compression with anti-zip-bomb limits, in-memory multi-level root->leaf
archive readers (`PmtilesArchive` and `@derive(Copy)` `PmtilesZeroAllocView`), and a canonical
clustered deduplicating `PmtilesWriter` — written in pure **Blood `v0.0.26`**, inspired by
[`stadiamaps/pmtiles-rs`](https://github.com/stadiamaps/pmtiles-rs) (`pmtiles 0.28.1`) and the
[Protomaps PMTiles v3 specification](https://github.com/protomaps/PMTiles/blob/main/spec/v3/spec.md).

## Highlights

- **Exact 64-bit Hilbert Curve Bijection (`hilbert.blood`):**
  - Branchless 2-bit-per-axis (64-byte LUT) `zxy_to_tile_id(z, x, y)` and `tile_id_to_zxy(tile_id)`
    covering all official PMTiles v3 zooms `0..=26` (`MAX_ZOOM = 26`, `MAX_TILE_ID = 6_004_799_503_160_660`)
    plus extended 64-bit `zxy_to_tile_id_u64` / `tile_id_to_zxy_u64` for zooms `0..=31` (`pmtiles-rs` parity).
  - O(1) zero-allocation quadtree navigation via `parent_tile_id`, `children_tile_ids`, and
    `zoom_of_tile_id`, exhaustively verified 1:1 against the PMTiles v3 specification rotation algorithm.
- **127-Byte Canonical Header (`header.blood`):**
  - Parses and validates `"PMTiles"` magic, `spec_version == 3`, all little-endian section offsets,
    tile statistics, `clustered`, `Compression` (`Unknown`, `None`, `Gzip`, `Brotli`, `Zstd`),
    `TileType` (`Unknown`, `Mvt`, `Png`, `Jpeg`, `Webp`, `Avif`, `Mlt`), zoom bounds, and lossless
    E7 fixed-point geographic bounds & center (plus `f64` degree accessors).
  - Zero-allocation canonical serialization (`write_header_into`, `Header.to_bytes`).
- **LEB128 Varint Columnar Directories & Zero-Alloc Lookup (`directory.blood`):**
  - Overflow-safe LEB128 `u64` varint codec rejecting >10-byte and overflow encodings.
  - Full columnar PMTiles v3 directory decoding (`Directory.decode`, zero-alloc `decode_directory_into`)
    and canonical serialization (`serialize_directory`, optimizing contiguous offsets to `0`).
  - O(log N) binary search (`Directory.find_tile`, `find_tile_in_entries`) respecting `run_length`
    and leaf pointers (`run_length == 0`).
  - Zero-allocation `@derive(Copy)` streaming (`DirEntryIter`) and raw lookup (`find_tile_in_raw_dir`)
    directly over uncompressed `[u8]` directories with **0 heap allocations**.
- **Pure Blood Compression & Anti-Zip-Bomb Protection (`compress.blood`):**
  - `Compression.None` (zero-copy via `PmtilesZeroAllocView`), `Compression.Gzip` (RFC 1952 GZIP +
    RFC 1951 DEFLATE inflate/deflate + IEEE CRC-32 via pure Blood `std.compress.gzip` & `std.hash.crc32`),
    and `Compression.Zstd` (via pure Blood `std.compress.zstd`).
  - Every decompression call enforces `max_decompressed_bytes` (`DEFAULT_MAX_DECOMPRESSED_BYTES = 64 MiB`),
    rejecting zip bombs with `PmtilesError.DecompressionLimitExceeded`.
- **Two-Level & Multi-Level Archive Readers (`reader.blood`):**
  - `PmtilesArchive.open` / `open_with_limit`: supports `None`, `Gzip`, and `Zstd` directories/metadata/tiles,
    multi-level root -> leaf traversal (up to `MAX_LEAF_DEPTH = 3` with cycle protection), zero-copy raw
    tile slices (`get_tile_slice`), decompressed tiles (`get_tile_decompressed`), `get_metadata_json()`,
    and depth-first `iter_all_tiles()` / `collect_all_tiles()`.
  - `PmtilesZeroAllocView.parse`: `@derive(Copy)` zero-allocation reader for `internal_compression == None`
    archives — proven `@budget(max_heap_allocs: 0)` for root -> leaf -> tile slice lookup.
- **Canonical Clustered Deduplicating Writer (`writer.blood`):**
  - `PmtilesWriter` sorts tiles by Hilbert `tile_id` (`clustered = true`), rejects duplicate tile IDs,
    skips empty tiles per spec, deduplicates identical payloads globally (BLAKE3 fingerprint + exact byte
    equality verification) and consecutively (`run_length > 1` collapsing), automatically splits into
    root + leaf directories when exceeding `max_root_dir_bytes`, and emits tightly packed canonical
    PMTiles v3 archives readable by upstream Rust `pmtiles`, `go-pmtiles`, and `pmtiles.js`.
- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only) — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`
  (`0` host imports).

## Installation

Add `pmtiles` to your `package.blood`:

```blood
Package {
    name: "my_tile_server"
    src: "."
    deps: [
        Dep { name: "pmtiles", git: "https://github.com/Blood-Libs/pmtiles", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Reading a PMTiles v3 Archive (`None`, `Gzip`, or `Zstd`)

```blood
let ar: pmtiles.PmtilesArchive = pmtiles.PmtilesArchive.open(archive_bytes)?
let meta: str = ar.get_metadata_json()?
let _ = (ar.header.tile_type.content_type(), ar.header.min_zoom, ar.header.max_zoom, meta)

if ar.get_tile_decompressed(12u8, 2174u32, 1492u32)? is .Some(mvt_bytes) {
    let _ = mvt_bytes.len()
}

let it: pmtiles.TileArchiveIter = ar.iter_all_tiles()
loop {
    let .Some(entry) = it.next()? else { break }
    let _ = (entry.tile_id, entry.offset, entry.length, entry.run_length)
}
```

### Zero-Allocation Lookup (`@budget(max_heap_allocs: 0)`)

```blood
let view: pmtiles.PmtilesZeroAllocView = pmtiles.PmtilesZeroAllocView.parse(uncompressed_pmtiles)?
if view.get_tile(10u8, 512u32, 384u32)? is .Some(tile_slice) {
    let _ = tile_slice.len()
}
```

### Building a Clustered, Deduplicated PMTiles v3 Archive

```blood
let cfg: pmtiles.PmtilesWriterConfig = pmtiles.PmtilesWriterConfig.new(.Mvt)
cfg.internal_compression = .Gzip
cfg.tile_compression = .Gzip
cfg.metadata_json = "{\"name\":\"Demo Tiles\",\"vector_layers\":[{\"id\":\"roads\"}]}"

let w: pmtiles.PmtilesWriter = pmtiles.PmtilesWriter.new(cfg)
w.add_tile(0u8, 0u32, 0u32, root_tile_bytes)?
w.add_tile(1u8, 0u32, 0u32, ocean_tile_bytes)?
w.add_tile(1u8, 0u32, 1u32, ocean_tile_bytes)? // collapsed into run_length=2
let archive: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `PmtilesError`, `Compression`, `TileType`, PMTiles v3 constants, and checked arithmetic |
| `hilbert.blood` | Branchless 64-byte LUT Hilbert curve `zxy_to_tile_id` / `tile_id_to_zxy` (`z = 0..=26` + extended `0..=31`), `TZ_VALUES`, `TileCoord`, `parent_tile_id`, `children_tile_ids` |
| `header.blood` | 127-byte `Header.parse`, validation (`validate`, `validate_bounds`), E7 degree accessors, and zero-alloc `write_header_into` / `to_bytes` |
| `directory.blood` | Overflow-safe LEB128 varints, columnar `Directory`, O(log N) binary search, canonical `serialize_directory`, zero-alloc `decode_directory_into`, `DirEntryIter`, and `find_tile_in_raw_dir` |
| `compress.blood` | Pure Blood `Compression.{None,Gzip,Zstd}` codecs & `crc32_ieee` with explicit `max_decompressed_bytes` anti-zip-bomb ceiling |
| `reader.blood` | `PmtilesArchive` (multi-level root->leaf lookup up to depth 3, metadata JSON, `TileArchiveIter`) and zero-alloc `@derive(Copy)` `PmtilesZeroAllocView` |
| `writer.blood` | Canonical clustered deduplicating `PmtilesWriter` with automatic root->leaf directory splitting and precompressed passthrough |
| `pmtiles_tests.blood` | 24 unit & integration tests (official Hilbert vectors `z = 0..=26` + `27..=31`, exhaustive `z = 0..=6` bijection, 127B header, varint/directory edge cases, real 265B upstream `leaf.pmtiles`, GZIP/Zstd & anti-zip-bomb, writer dedup/runs/leaf splits, depth 3 vs 4 & cycle guard) |
| `property_tests.blood` | 6 tests: `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests (Hilbert, directory, writer round-trips), and zero-trap fuzzing |

## Feature Parity vs Upstream (`stadiamaps/pmtiles-rs` `0.28.1`)

| Feature | Status | Notes |
|---|---|---|
| Hilbert Curve `zxy <-> tile_id` + Quadtree Helpers | Full + beyond | Official spec `0..=26` (`MAX_ZOOM = 26`) + extended `0..=31`, plus O(1) `parent_tile_id` & `children_tile_ids`; branchless 64B LUT, 0 allocs |
| 127-Byte PMTiles v3 Header Parse & Serialize | Full | Lossless E7 fixed-point storage + `f64` accessors, strict version `3` & section/bounds validation, zero-alloc `write_header_into` |
| Columnar Varint Directory + Binary Search | Full + beyond | Owned `Directory` + zero-alloc `decode_directory_into`, `DirEntryIter`, and `find_tile_in_raw_dir` (`@budget(max_heap_allocs: 0)`) |
| `Compression::None`, `Gzip`, `Zstd` | Full | Pure Blood (`std.compress.{gzip,zstd}`) with explicit `max_decompressed_bytes` anti-zip-bomb limit; no C libraries |
| `Compression::Brotli` | Deferred | Returns `PmtilesError.UnsupportedCompression { compression: .Brotli }` to keep zero external dependencies |
| In-Memory Multi-Level Archive Reader & Tile Iterator | Full | `PmtilesArchive` + `@derive(Copy)` `PmtilesZeroAllocView` (depth limit `MAX_LEAF_DEPTH = 3` + cycle detection) |
| Clustered Deduplicating Archive Writer | Full | Hilbert clustering sort, BLAKE3 + exact-byte content dedup, run-length collapsing, automatic root->leaf splitting, precompressed mode |
| Network / Async Backends (`http`, `s3`, `mmap`, `tokio`) | Out of scope (pure core) | Core library is intentionally pure `[u8]` (`caps: []`, freestanding `wasm32-unknown-unknown`) |

## Known Limitations

- **Brotli compression:** `Compression.Brotli` is recognized in headers and `Compression.content_encoding()`,
  but decompressing/compressing Brotli sections returns `PmtilesError.UnsupportedCompression` so the core
  package stays zero-dependency (`std` only).
- **Pure in-memory buffer API:** Archives are read from `[u8]` slices (compatible with mmap, WASM linear
  memory, and embedded assets) and built into `Vec<u8>`; HTTP range-request / S3 / file backends belong
  in host-capability wrapper packages.
- **Strict v3 version check:** `Header.parse` requires `spec_version == 3` per the PMTiles v3 specification
  (rejecting legacy v1/v2 archives and pre-v3 prototype fixtures carrying ASCII `'3'` = `51`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `pmtiles` 0.28.1 + `bytes` 1.10 using identical fixtures, identical FNV-1a 64-bit output checksums (`15373362812879265768`), ABBA interleaving, and `5×` liveness gates. Full harness and all 206 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 201-pmtiles Benchmark Workload (Protomaps PMTiles v3 Map Tile Archive Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.765 ms/call | 0.815 ms/call | **Blood 1.07× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1964 KiB | 2276 KiB | -14% |
| **Native ELF binary** (stripped release) | 151.4 KiB | 310.7 KiB | -51% |
| **Release build time** (cold) | 2.2s | 6.4s | 2.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.815 ms/call | 0.835 ms/call | **Blood 1.02× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 11.6 KiB / **4.8 KiB** | 28.2 KiB / 12.1 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 7.5 KiB / **4.1 KiB** | 26.4 KiB / 12.5 KiB | -67% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.13s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.07× faster natively** (`0.765 ms` vs `0.815 ms`) and **Blood is 1.02× faster in WASM32** (-67% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the Apache License, Version 2.0 (`LICENSE`). See `NOTICE.md` for upstream attributions.
