<div align="center">

# Mythos

**A UCI chess engine written in Rust.**

</div>

Mythos is an engine I'm building from scratch to learn rust and coding in general, and end up with a good engine of my own.

It speaks the [UCI protocol](https://backscattering.de/chess/uci/), so it plugs
into any standard chess GUI.

## Building

You'll need **Rust 1.85 or later**.

```bash
git clone https://github.com/dhg14n9/mythos.git
cd mythos
cargo build --release
```

By default the build targets your local CPU (`target-cpu=native` in
`.cargo/config.toml`), which enables the faster PEXT move-generation path on CPUs
with BMI2.

## Android ARM64 builds

The manual GitHub Actions workflow at `.github/workflows/android.yml` produces two Android/Bionic AArch64 binaries:

- `mythos-2.0.0-android-arm64-neon` — portable ARM64 NEON; does not require DotProd.
- `mythos-2.0.0-android-arm64-dotprod` — uses the ARM signed-int8 `SDOT` instruction in the NNUE first layer and requires FEAT_DotProd.

The NNUE first-layer weights are signed `i8`. Its pairwise activation produces input bytes in the range 0–127, so the DotProd kernel can use signed `SDOT` directly without changing the network's arithmetic. The baseline build uses a NEON widening-multiply kernel instead. Both variants use NEON for the pairwise activation and floating-point NNUE layers. The workflow compiles the ARM tests, runs the host correctness suite, checks the ELF architecture and 16 KiB load-segment alignment, and verifies the actual SIMD instructions in each binary.

Use the NEON binary on general AArch64 devices. Use the DotProd binary only on devices whose CPU supports ARM DotProd.

## Thanks

Mythos leans heavily on the work and generosity of the computer-chess community:

- **[Reckless](https://github.com/codedeliveryservice/Reckless)** by codedeliveryservice 
- The **[Chess Programming Wiki](https://www.chessprogramming.org/)** — the
  indispensable reference for essentially every technique here.
- **[Perft results](https://www.chessprogramming.org/Perft_Results)** and Andrew
  Wagner's [verified perft suite](http://www.rocechess.ch/perft.html) for
  move-generation correctness.
- **[PeSTO](https://www.chessprogramming.org/PeSTO%27s_Evaluation_Function)** by
  Ronald Friederich — the tapered piece-square tables and material values used by
  the legacy evaluation.
- **[OpenBench](https://github.com/AndyGrant/OpenBench)** by Andrew Grant — Mythos
  used for sprt, SPSA tuning
- **[bullet](https://github.com/jw1912/bullet)** by jw1912 — NNUE trainer,
  and bulletformat for the training-data format.
- **[Leela Chess Zero](https://lczero.org/)** and everyone who contributes games
  to it — the T91 run's data is what the current net is pretrained on
- My big brother's RTX 2060 Super for training the current net. 


## License

Mythos is released under the [MIT License](LICENSE). I don't really expect anyone to care about this 
but if you do, (Thank you!! :3) just do whatever you want with it honestly. 

---

*Mythos is written and maintained by Do Hoang Giang.*
