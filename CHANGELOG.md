# Changelog

All notable changes to `pmtiles` (`Blood-Libs/pmtiles`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Protocol Types (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `PmtilesError`, `Compression` (`Unknown`, `None`,
    `Gzip`, `Brotli`, `Zstd`), `TileType` (`Unknown`, `Mvt`, `Png`, `Jpeg`, `Webp`, `Avif`, `Mlt`),
    checked `u64`/`u32` arithmetic, and PMTiles v3 protocol constants (`HEADER_SIZE = 127`,
    `MAX_ROOT_DIR_BYTES = 16_257`, `MAX_LEAF_DEPTH = 3`, `DEFAULT_MAX_DECOMPRESSED_BYTES = 64 MiB`).
- **Hilbert Curve TileId Bijection (`hilbert.blood`):**
  - Zero-allocation, branchless 64-byte LUT `zxy_to_tile_id` / `tile_id_to_zxy` for zooms `0..=26`
    (`MAX_ZOOM = 26`, `MAX_TILE_ID = 6_004_799_503_160_660`) plus extended 64-bit `zxy_to_tile_id_u64` /
    `tile_id_to_zxy_u64` for zooms `0..=31`, `TZ_VALUES`, `TileCoord`, and O(1) `parent_tile_id`,
    `children_tile_ids`, and `zoom_of_tile_id`.
- **127-Byte PMTiles v3 Header Codec (`header.blood`):**
  - `Header.parse`, `Header.validate`, `Header.validate_bounds`, zero-alloc `write_header_into` /
    `Header.to_bytes`, and `f64` degree accessors over lossless E7 fixed-point coordinates.
- **LEB128 Varint Columnar Directory Codec (`directory.blood`):**
  - Overflow-safe `read_varint` / `write_varint_into` / `push_varint` / `varint_len`.
  - Owned `Directory` (`decode`, O(log N) `find_tile`, canonical `serialize` optimizing contiguous
    offsets to `0`), zero-alloc `decode_directory_into` & `find_tile_in_entries`, and `@derive(Copy)`
    zero-alloc `DirEntryIter` & `find_tile_in_raw_dir` over raw uncompressed `[u8]` directories.
- **Pure Blood Compression (`compress.blood`):**
  - `Compression.None`, `Compression.Gzip` (RFC 1952 GZIP + RFC 1951 DEFLATE + IEEE CRC-32),
    `Compression.Zstd`, and `crc32_ieee`, all enforcing explicit `max_decompressed_bytes`
    anti-zip-bomb limits with zero external dependencies.
- **Archive Readers (`reader.blood`):**
  - `PmtilesArchive` (`open`, `open_with_limit`, multi-level root->leaf lookup up to depth 3 with
    cycle protection, `get_tile_slice`, `get_tile`, `get_tile_decompressed`, `get_metadata_json`,
    and depth-first `iter_all_tiles` / `collect_all_tiles`).
  - `@derive(Copy)` `PmtilesZeroAllocView` (`parse`, `find_entry`, `get_tile`, `get_tile_by_id`)
    proven `@budget(max_heap_allocs: 0)` for `internal_compression == None` archives.
- **Canonical Archive Writer (`writer.blood`):**
  - `PmtilesWriter` with Hilbert clustering sort, duplicate `tile_id` rejection, empty-tile
    skipping, BLAKE3 + exact-byte content deduplication, consecutive `run_length` collapsing,
    precompressed passthrough, and automatic root->leaf splitting when exceeding `max_root_dir_bytes`.
- **Verification Suite (`pmtiles_tests.blood`, `property_tests.blood`):**
  - 30 tests covering official Hilbert vectors (`z = 0..=26` + `27..=31`), exhaustive `z = 0..=6`
    bijection, 127B header validation, upstream malformed directory vectors, real 265B upstream
    `leaf.pmtiles` fixture, GZIP/Zstd & anti-zip-bomb rejection, writer dedup/runs/leaf splits,
    leaf depth 3 vs depth 4 & cycle guards, `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    property tests, and zero-trap fuzzing.
