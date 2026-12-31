# statrs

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
