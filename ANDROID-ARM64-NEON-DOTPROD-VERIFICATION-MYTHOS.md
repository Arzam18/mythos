# Mythos Android ARM64 NEON / DotProd verification notes

## Source findings

The submitted source used AVX2 for the quantized NNUE first layer and optionally AVX-VNNI (`dpbusd`) for unsigned-input × signed-int8-weight accumulation. No AArch64 NEON or ARM DotProd implementation was present.

The NNUE first-layer weights are signed `i8`. The paired activation clamps both accumulators to 0..255 and shifts their product right by 9. Therefore, the generated activation input is bounded by `floor(255 × 255 / 512) = 127`. The result still fits the positive signed-`i8` range (0..=127), so reinterpreting these values as positive `i8` is safe, allowing the DotProd implementation to use signed `SDOT` without an offset/correction term.

## Implemented paths

- **ARM64 NEON:** pairwise activation, signed-byte first-layer multiplication using widening NEON multiplies, and FMA-based L2/L3 kernels.
- **ARM64 DotProd:** the same NEON support plus a dedicated signed-int8 `SDOT` kernel for L1.
- **Existing x86:** the AVX2 and AVX-VNNI code paths are retained.
- **Other targets:** the scalar fallback is retained.

No runtime CPU dispatch is used. The Android workflow builds two separate binaries, and the DotProd binary must only be run on a processor that supports FEAT_DotProd.

## Checks completed in this workspace

- Parsed `.github/workflows/android.yml` and checked the shell syntax of every `run` block.
- Compiled an isolated AArch64 Clang probe for the NEON integer and floating-point intrinsics used by the port.
- Compiled the DotProd probe with `-march=armv8.2-a+dotprod` and inspected the object disassembly; it contains `sdot`.
- Inspected the layout and bounds of the engine's NNUE int8 weights and activation data against the scalar implementation.

## Checks not completed here

This environment does not have `rustc`, `cargo`, or the Android NDK installed, and it cannot resolve the Rust distribution host. Consequently, the modified Rust crate has **not** been compiled or executed in this workspace, and no Android ELF or DroidFish runtime test has been produced here.

The new GitHub Actions workflow scopes NEON/DotProd compiler flags to `aarch64-linux-android`, keeping ARM-only target features off host build scripts and proc-macros. It is set up to:

1. Run the Mythos host correctness suite.
2. Cross-compile the AArch64 test harness for NEON and DotProd (compile-only on the x86 runner).
3. Build the two Android/Bionic binaries using NDK r27c and API 24.
4. Verify AArch64 PIE output, `/system/bin/linker64`, 16 KiB load-segment alignment, no `libc++_shared.so` dependency, NEON instructions in the baseline build, and an actual `sdot` instruction in the DotProd build.

The first GitHub Actions run is therefore the required Rust/NDK compile gate. After it succeeds, the two artifacts still need separate UCI/DroidFish runtime checks on a NEON-only device and a DotProd-capable device.
