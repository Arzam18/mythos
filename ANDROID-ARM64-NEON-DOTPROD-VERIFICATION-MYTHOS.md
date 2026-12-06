# Mythos Android ARM64 NEON / DotProd verification notes

## Source findings

The submitted source used AVX2 for the quantized NNUE first layer and optionally AVX-VNNI (`dpbusd`) for unsigned-input × signed-int8-weight accumulation. No AArch64 NEON or ARM DotProd implementation was present.

The NNUE first-layer weights are signed `i8`. The paired activation clamps both accumulators to 0..255 and shifts their product right by 9. Therefore, the generated activation input is bounded by `floor(255 × 255 / 512) = 127`. The result fits the positive signed-`i8` range (0..=127), so reinterpreting these values as positive `i8` is safe, allowing the DotProd implementation to use signed `SDOT` without an offset/correction term.

## Implemented paths

- **ARM64 NEON:** pairwise activation, signed-byte first-layer multiplication using widening NEON multiplies, and FMA-based L2/L3 kernels.
- **ARM64 DotProd:** the same NEON support plus a dedicated signed-int8 `SDOT` kernel for L1.
- **Existing x86:** the AVX2 and AVX-VNNI code paths are retained.
- **Other targets:** the scalar fallback is retained.

No runtime CPU dispatch is used. The Android workflow builds two separate binaries, and the DotProd binary must only be run on a processor that supports FEAT_DotProd.

## First GitHub Actions run and correction

The initial Android ARM64 NEON/DotProd workflow reached Rust compilation. Its only reported error was the DotProd accumulator initialization calling `vdupq_n_s32(0)` before entering the function's `unsafe` block. Rust requires this target-feature intrinsic to be called inside an unsafe context; enabling `+neon,+dotprod` in Cargo's target flags does not remove that language-level requirement.

The initialization has been moved inside the existing `unsafe` block. No NNUE arithmetic, data layout, activation bounds, or instruction selection was changed by this correction.

## Checks completed in this workspace

- Inspected the failing source line against the uploaded Mythos source and the previously prepared ARM port.
- Confirmed the failure was limited to the DotProd accumulator initialization occurring outside `unsafe`.
- Applied the minimal source correction and verified the modified source contains the initialization inside the existing `unsafe` block.
- Preserved the existing full Android workflow, which separately builds NEON and DotProd and checks the resulting ELF and disassembly.

## Checks still pending

This workspace does not have `rustc`, `cargo`, or the Android NDK installed. Therefore, the corrected Rust crate has not been compiled here. The corrected source must be pushed and the GitHub Actions workflow rerun. A successful CI build still needs separate UCI/DroidFish runtime tests; the DotProd binary must only be run on a FEAT_DotProd-capable processor.
