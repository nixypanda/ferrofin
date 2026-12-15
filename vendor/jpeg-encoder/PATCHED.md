# Vendored jpeg-encoder 0.7.1

This is the crates.io `jpeg-encoder` 0.7.1 package (sha256
`a0370574b86f7eca156b9f298392b5e69a23f8c86f3f865add60bbc2e79467a6`, matching
the checksum in the root `Cargo.lock` before vendoring) with one change.
Only its `src/`, `Cargo.toml` and `LICENSE-*` files are vendored; its README
and packaging metadata are not. The root `Cargo.toml` patches it in through
`[patch.crates-io]`, the same mechanism as `vendor/icu_collator`.

## The change

`src/encoder.rs`, `init_components`: component IDs are 1-based instead of
0-based — `1` for luma, `1, 2, 3` for YCbCr, `1, 2, 3, 4` for CMYK/YCCK.

JFIF requires IDs 1/2/3 for YCbCr (as libjpeg/Skia write). Upstream 0.7.1
writes 0/1/2, which most decoders tolerate by binding components
positionally, but an LG webOS TV decoder misreads them and renders the
image green with horizontal stripes. The component ID is only emitted in
the SOF and SOS headers (`src/writer.rs` writes `component.id` in both);
quantization/Huffman table selection uses the separate table indices, and
encoding binds components by vector position, so no other behaviour
changes.

## Upstream tests

`src/lib.rs` carries upstream's unit tests, which decode the encoded output
with `jpeg-decoder` (the `[dev-dependencies]` entry is kept for them). Run
against this vendored copy with `cargo test --manifest-path
vendor/jpeg-encoder/Cargo.toml`: 32 passed, plus 2 doctests. Ferrofin's own
suite also exercises this encoder through `crates/ferrofin-drawing`,
including a regression test asserting the SOF0 component IDs are 1, 2, 3.
