# NOTICE

`pmtiles` (`Blood-Libs/pmtiles`) is an independent, clean-room pure Blood implementation of the
Protomaps PMTiles v3 binary map tile archive format, including Hilbert curve TileId bijection,
127-byte header parsing & serialization, LEB128 varint columnar directory encoding/decoding,
zero-allocation streaming & lookup views, pure Blood GZIP/Zstd compression with anti-zip-bomb
limits, multi-level root->leaf archive reading, and a canonical clustered deduplicating writer.

## Upstream References Studied

- **Project:** `stadiamaps/pmtiles-rs` (crate `pmtiles` `0.28.1`)
  - **Repository:** <https://github.com/stadiamaps/pmtiles-rs>
  - **Commit studied:** `3f373726bd6c0c85bd69fe162a98ce355ed05691` (following `v0.28.1`)
  - **Original Authors:** Luke Seelenbinder (`luke.seelenbinder@stadiamaps.com`), Yuri Astrakhan (`YuriAstrakhan@gmail.com`), and contributors
  - **Original License:** `MIT OR Apache-2.0`
- **Specification:** Protomaps PMTiles v3 Specification
  - **Repository:** <https://github.com/protomaps/PMTiles> (`spec/v3/spec.md`)
  - **Original Authors:** Brandon Liu and Protomaps contributors
  - **Original License:** `BSD-3-Clause`

## Specifications Implemented

- **Protomaps PMTiles v3 (`spec/v3/spec.md`):**
  - 64-bit Hilbert curve `(z, x, y) <-> tile_id` bijection for `z = 0..=26` (`MAX_ZOOM = 26`,
    safe 53-bit integer range `0..=6_004_799_503_160_660`) plus extended 64-bit support
    (`z = 0..=31`, `MAX_TILE_ID_U64 = 6_148_914_691_236_517_204`), `TZ_VALUES`, `parent_tile_id`,
    and `children_tile_ids`.
  - 127-byte little-endian Header (`"PMTiles"` magic, `spec_version == 3`, section offsets/lengths,
    tile counts, `clustered`, `Compression`, `TileType`, zoom range, E7 fixed-point geographic
    bounds and center).
  - Columnar LEB128 varint Directory format (`num_entries`, `tile_id` deltas, `run_length`,
    `length`, contiguous `offset == 0` optimization), O(log N) binary search, and multi-level
    root -> leaf resolution (depth cap `MAX_LEAF_DEPTH = 3` + cycle detection).
  - RFC 1952 GZIP (RFC 1951 DEFLATE + IEEE CRC-32) and RFC 8878 Zstandard internal/tile
    compression via pure Blood `std.compress.{gzip,zstd}` with explicit `max_decompressed_bytes`
    anti-zip-bomb limits.

This repository contains no code copied verbatim from any upstream Rust, Go, or TypeScript
implementation; all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the Apache License, Version 2.0 (see `LICENSE`).
