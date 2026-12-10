# Changelog

## 0.2.0 (unreleased)

- susz 0.7: the file always carries the INDEX section; `--no-index` is gone.
  `write_env` takes susz 0.7's `Options` (no `index` field).
- olean-export 0.9.1 (was 0.8.0): big Nat literals through `dashu-int`
  (MIT or Apache-2.0) in place of LGPL `malachite-nz`, so binaries no longer
  link LGPL code.
- Inductive types hand susz `isReflexive` and the lean4export 3.2 flags the
  way `olean-export -f ndjson | susz pack` packs them.
- Rust 1.95 or later (was 1.100).
- Lean versions unchanged: 4.26 to 4.36. Lean 4.37+ (`.olean` format 4, the
  kernel renovation) waits for olean-export.

## 0.1.0 (2026-11-23)

- `.olean` files straight to Susz: olean-export 0.8.0's records into susz
  0.3.0's `Packer`, byte for byte what `olean-export -f ndjson | susz pack`
  writes.
