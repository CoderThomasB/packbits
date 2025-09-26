# Packbits AI Contributor Notes

## Architecture and data flow

- This crate is a single procedural macro `#[pack]` defined in `src/lib.rs` that forwards to `pack::expand`.
- Expansion pipeline lives under `src/pack/`: `args.rs` parses attribute options, `layout.rs` walks the struct to compute bit placements, `generator.rs` emits conversions/docs, and `diagram.rs` renders the ASCII layout snippet.
- `layout::FieldSpec` is the source of truth for field widths/offsets, drives both codegen and docs. Anything that affects bit math should go through `Layout::process_field` once.
- The generator emits `From`/`TryFrom` impls for `[u8; N]` (and optional integer types) plus doc comments. Fallibility hinges on `layout.fallible`, which is flagged whenever a field is `FieldKind::Custom`.

## Macro semantics to remember

- Without arguments the macro defaults to a 1-byte container and generates `From/TryFrom` for `u8`; `ContainerOpts::parse` enforces that `bytes = N` and integer shorthands are mutually exclusive.
- Field widths: primitives infer their bit width via `FieldKind::inferred_width`; every other type must supply `#[bits(W)]` and conversions to the minimal unsigned carrier (`u8`‒`u128`).
- `#[skip(N)]` reserves N bits before the current field; the planner rejects overlaps or overflow beyond the selected container size.
- Bit order flips only the per-byte indexing; see `BitOrder::adjust_in_byte` when touching packing math and `BitOrder::display_within` when changing the diagram renderer.
- Doc output is appended to the cleaned struct (`Attrs::strip_field_attrs`) so the public struct retains only user-visible attributes.

## Working on code generation

- Reuse `Chunk::for_field` helpers when adjusting packing/unpacking; both read- and write-paths depend on it, so changes must stay symmetric.
- `Generator::custom_try_from` hardcodes `&'static str` errors; introducing richer diagnostics requires updating all conversion call sites and tests.
- When adding new per-field directives, update `attrs.rs`, propagate metadata into `FieldSpec`, extend `Layout::process_field`, then teach `Generator` how to read/write it.

## Tests, examples, and benches

- Run all tests with `cargo test --all --locked --quiet`; repositories and CI expect the `--locked` flag.
- Compile-fail coverage lives in `tests/ui/*.rs` driven by `tests/ui.rs`. Update `.stderr` files via `TRYBUILD=overwrite cargo test --test ui` if diagnostics change.
- Functional roundtrips live under `tests/*.rs` (e.g. `tests/bool_and_bytes.rs`, `tests/nested_struct.rs`); follow their style when adding scenarios.
- Criterion benchmarks (compare with other crates) are in `benches/bitfield_compare.rs`; execute with `cargo bench --bench bitfield_compare`.
- Demonstration code for docs resides in `examples/`; keep them compiling under `cargo test --examples` when touching public APIs.

## Conventions and gotchas

- Always maintain little-endian semantics for multi-byte primitives (`to_le_bytes`/`from_le_bytes`) and mask inputs before writing; see `Generator::gen_to_bytes_stmt`.
- `layout.rs` fabricates synthetic field identifiers (`__fN`) for tuple structs—mirror that pattern if adding new destructuring logic.
- Keep diagrams stable: `diagram.rs` assumes two bytes per row and centers width labels only when the span fits; adjust tests there if formatting rules change.
- Bump `Cargo.toml` `rust-version` only when absolutely necessary (currently 1.85); downstream crates rely on this proc macro being `no_std`-friendly.

## Where to start when exploring

- `README.md` gives the public mental model; `examples/packet.rs` mirrors a realistic usage scenario.
- Skim `tests/trybuild` outputs (`tests/ui/*.stderr`) to understand expected diagnostics before altering error messages.
- Use `pack::expand` as the entry point in debugging sessions; logging is easiest by temporarily injecting `eprintln!` and rerunning a focused test.
