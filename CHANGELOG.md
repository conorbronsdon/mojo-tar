# Changelog

## 0.2.0 — 2026-08-11

- **Builds on released Mojo 1.0.** The pixi channel moved from
  `max-nightly` to `max` and the dependency pin from `>=1.0.0b3.dev…` to
  `>=1.0,<2`; CI installs `mojo==1.0.0` from PyPI instead of the nightly
  index with `--prerelease allow`. The weekly drift check still runs
  against the latest nightly, so the repo still reports when the language
  moves under it. No source changes were needed.
- README test count corrected: 29 → 38. Robustness re-checked with 600
  mutated archives — zero crashes, zero hangs.

## 0.1.0 — 2026-07-05

Initial release. Pure-Mojo tar reader and writer mirroring Python's
`tarfile` API. Reads ustar (with the `prefix` field), GNU long names, and
pax extended headers (`path`/`size`/`linkpath`), with both octal and
base-256 numeric fields. A bad-checksum member is skipped and recorded in
`TarReader.warnings` rather than aborting the archive; garbage or
truncated input raises cleanly. `TarWriter` emits ustar archives with
automatic pax long-name headers for names over 100 bytes, plus
`add_dir`/`add_symlink`. 29 tests, with writer output verified
interoperable against system GNU `tar`.
