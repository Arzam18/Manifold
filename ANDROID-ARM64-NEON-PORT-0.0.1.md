# Manifold 0.0.1 — Android ARM64 NEON port

## Source and scope

This port is based on the uploaded `Manifold-main.zip` source snapshot. The engine is a
Rust 2024 workspace; the Android executable is `mf-uci`'s `manifold` binary. The network
is not included in the uploaded archive and is downloaded by CI from the exact asset
and checksum already documented by the upstream README.

The port is intentionally limited to the NNUE SIMD backend and the associated backend
selection/tests. Chess rules, move generation, search, UCI behavior, network contents,
quantization, and network file format are unchanged.

## AArch64 backend

`crates/mf-nnue/src/simd.rs` now exposes `SimdBackend::Neon`. AArch64 is the only target
where this backend reports support; Advanced SIMD is part of the targeted AArch64
application profile. The implementation uses baseline NEON and does not require
DotProd/SDOT/UDOT.

Vector kernels cover:

- i16 HalfKA accumulator row add/subtract with wrapping lane arithmetic;
- signed i8 threat-row widening and i16 accumulator add/subtract;
- eight-lane i32 PSQT row add/subtract;
- fused HalfKA/threat accumulator updates;
- accumulator rebase operations;
- feature-transformer clipping, pairwise multiplication, and scaling;
- dense affine FC0/FC1/FC2 forward projection with signed weights and unsigned activations.

The AVX2 and AVX-VNNI code paths remain unchanged. Sparse FC0's chunk-major weight
layout and optimized kernels currently exist only for AVX2. Production dispatch selects
NEON with `sparse_fc0=false`, and explicit `ForwardMode::new(Neon, true)` is rejected
rather than entering an unsupported kernel. All other NNUE processing remains vectorized
where this backend has an implementation; no approximate arithmetic is introduced.

## Android build

- Rust toolchain: the repository-pinned `1.97.1`;
- Rust target: `aarch64-linux-android`;
- Android NDK: r27c (`27.2.12479018`);
- Android API: 24;
- codegen: generic AArch64 + NEON (no DotProd requirement);
- linker: NDK `aarch64-linux-android24-clang`;
- executable: PIE with 16 KiB maximum/common page size;
- network: embedded from `nets/main.nnue` after SHA-256 validation;
- artifact: standalone `manifold` executable, network not separately shipped.

The complete workflow is `.github/workflows/android.yml`.

## Validation strategy

CI runs the repository's existing formatting, Clippy, workspace tests, and force-magic
move-generation test on the host. It also checks the NNUE backend across the added NEON
target using `cargo check -p mf-nnue --all-targets --target aarch64-linux-android`, then
builds the Android engine and verifies ELF architecture, interpreter, PIE type, 16 KiB
PT_LOAD alignment, shared dependencies, and emitted NEON instructions.

The uploaded preparation environment did not contain `rustc`, `cargo`, or `rustfmt`, so
no local Rust compilation, unit-test execution, or Android link is claimed here. The
actual target compile and executable verification must be confirmed by the GitHub Actions
run before device testing.
