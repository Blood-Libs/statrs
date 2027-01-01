# statrs

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/statrs/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/statrs/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/statrs@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/statrs/](https://blood-libs.github.io/statrs/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.228 ms | 1.235 ms | **Blood 1.01× faster** |
| WASM32 `Oz` gz | 22.5 KiB | 40.4 KiB | -44% |
| Native ELF / RSS | 228.7 KiB / 1920 KiB | 391.9 KiB / 2860 KiB | -42% ELF |
| LLVM Tests | 27/27 passed (1.23s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) statistical computing library — a zero-dependency,
zero-`unsafe`, `caps: []`, freestanding `wasm32-unknown-unknown`-compatible port
of Rust's [`statrs 0.19.1`](https://github.com/statrs-dev/statrs).

## Features

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `std` only.
- **Zero-Allocation Hot Paths:** Proven `@budget(max_heap_allocs: 0)` across all
  special functions, all continuous and discrete distribution evaluations
  (`pdf`/`ln_pdf`/`pmf`/`ln_pmf`/`cdf`/`sf`/`inverse_cdf`), all single-pass
  descriptive statistics, and reusable-scratch order statistics (`quantile_into`,
  `median_into`, `interquartile_range_into`, `ranks_into`).
- **Special Mathematical Functions:**
  - Error functions: `erf`, `erfc`, `erf_inv`, `erfc_inv` (`< 1e-14` relative accuracy)
  - Gamma family: `gamma`, `ln_gamma`, `digamma`, `inv_digamma`, `gamma_lr`,
    `gamma_ur`, `gamma_li`, `gamma_ui`, `inv_gamma_lr` (+ `checked_*` variants)
  - Beta family: `beta`, `ln_beta`, `beta_inc`, `beta_reg`, `inv_beta_reg`
    (+ `checked_*` variants)
  - Combinatorics & helpers: `factorial`, `ln_factorial`, `binomial`, `choose`,
    `ln_binomial`, `multinomial`, `checked_multinomial`, `harmonic`, `gen_harmonic`,
    `logistic`, `logit`, `checked_logit`, `evaluate_polynomial`
- **12 Continuous Distributions:**
  `Normal`, `StudentsT`, `ChiSquared`, `Gamma`, `Beta`, `Exp`, `Weibull`,
  `LogNormal`, `Uniform`, `Cauchy`, `Laplace`, `FisherSnedecor`
- **6 Discrete Distributions:**
  `Poisson`, `Binomial`, `Geometric`, `Bernoulli`, `NegativeBinomial`, `Hypergeometric`
- **Descriptive, Streaming, & Order Statistics:**
  - Single-pass slice statistics: `min`, `max`, `abs_min`, `abs_max`, `mean`,
    `variance`, `std_dev`, `population_variance`, `population_std_dev`,
    `geometric_mean`, `harmonic_mean`, `quadratic_mean`, `skewness`, `kurtosis`,
    `covariance`, `population_covariance`, `pearson_correlation`,
    `l1_norm`, `l2_norm`, `linf_norm`
  - Streaming 4th-order accumulator: `OnlineMoments`
  - In-place introselect & Hyndman-Fan type 8 quantiles: `order_statistic_in_place`,
    `median_in_place`, `quantile_in_place`, `percentile_in_place`,
    `lower_quartile_in_place`, `upper_quartile_in_place`,
    `interquartile_range_in_place`, `quantile_into`, `median_into`,
    `interquartile_range_into`, `ranks_into`, `ranks`, and owned `Data` container

## Installation

```sh
blood pkg add github:Blood-Libs/statrs@v0.1.0 --name statrs
```

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "statrs", caps: [] }
    ]
}
```

## Quick Start

```blood
namespace example

pub fn demo() -> f64 fails { statrs.NormalError, statrs.StudentsTError } {
    // Continuous distributions
    let n: statrs.Normal = statrs.Normal.new(100.0, 15.0)?
    let p_above: f64 = n.sf(130.0)
    let p95: f64 = n.inverse_cdf(0.95)

    let t: statrs.StudentsT = statrs.StudentsT.new(0.0, 1.0, 10.0)?
    let crit: f64 = t.inverse_cdf(0.975)

    // Special functions
    let g: f64 = statrs.gamma_lr(2.5, 3.0)
    let b: f64 = statrs.beta_reg(2.0, 5.0, 0.3)

    // Single-pass descriptive & zero-alloc order statistics
    let xs: [f64; 8] = [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]
    let ys: [f64; 8] = [1.5, 3.8, 4.1, 4.2, 5.3, 5.1, 6.8, 9.2]
    let r: f64 = statrs.pearson_correlation(xs, ys)
    let scratch: [f64; 8] = [0.0; 8]
    let med: f64 = statrs.median_into(xs, mut scratch) ?? 0.0

    p_above + p95 + crit + g + b + r + med
}
```

## Parity with `statrs 0.19.1`

| Area | Status |
|---|---|
| Error functions (`erf`, `erfc`, `erf_inv`, `erfc_inv`) | Full parity (`< 1e-14` relative accuracy, Halley-refined) |
| Gamma / Digamma / Incomplete Gamma + `inv_gamma_lr` | Full parity |
| Beta / Incomplete Beta / `inv_beta_reg` | Full parity |
| Factorial / Binomial / Multinomial / Harmonic / Logistic | Full parity |
| Core 12 continuous & 6 discrete distributions | Full parity (`pdf`/`ln_pdf`/`pmf`/`ln_pmf`/`cdf`/`sf`/`inverse_cdf`/moments) |
| Descriptive, online moments, norms, correlation, quantiles, ranks | Full parity + `kurtosis`, `pearson_correlation`, `l1`/`l2`/`linf` norms, zero-alloc `*_into` |
| PRNG sampling (`rand`) & multivariate `nalgebra` distributions | Not included (deterministic `caps: []` library) |

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `statrs` 0.19.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`15665989955199075307`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 328-statrs Benchmark Workload (Statistical Computing: Special Functions, Distributions, Descriptive & Order Statistics)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.228 ms/call | 1.235 ms/call | **Blood 1.01× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1920 KiB | 2860 KiB | -33% |
| **Native ELF binary** (stripped release) | 228.7 KiB | 391.9 KiB | -42% |
| **Release build time** (cold) | 2.7s | 7.8s | 2.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.353 ms/call | 1.821 ms/call | **Blood 1.35× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 80.1 KiB / **27.4 KiB** | 115.4 KiB / 44.2 KiB | -38% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 47.0 KiB / **22.5 KiB** | 92.5 KiB / 40.4 KiB | -44% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (1.23s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.01× faster natively** (`1.228 ms` vs `1.235 ms`) and **Blood is 1.35× faster in WASM32** (-44% `Oz` gz), with `0 unsafe`, `caps: []`, -42% native ELF, and -33% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
