# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure Blood `v0.0.26` port of `statrs 0.19.1` (`caps: []`, `0 unsafe`, `0` external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- Special functions: `erf`, `erfc`, `erf_inv`, `erfc_inv`, `gamma`, `ln_gamma`, `digamma`, `inv_digamma`, `gamma_lr`, `gamma_ur`, `gamma_li`, `gamma_ui`, `inv_gamma_lr`, `beta`, `ln_beta`, `beta_inc`, `beta_reg`, `inv_beta_reg`, `factorial`, `ln_factorial`, `binomial`, `choose`, `ln_binomial`, `multinomial`, `harmonic`, `gen_harmonic`, `logistic`, `logit`, and `evaluate_polynomial`.
- Continuous distributions: `Normal`, `StudentsT`, `ChiSquared`, `Gamma`, `Beta`, `Exp`, `Weibull`, `LogNormal`, `Uniform`, `Cauchy`, `Laplace`, and `FisherSnedecor`.
- Discrete distributions: `Poisson`, `Binomial`, `Geometric`, `Bernoulli`, `NegativeBinomial`, and `Hypergeometric`.
- Single-pass descriptive statistics (`min`, `max`, `abs_min`, `abs_max`, `mean`, `variance`, `std_dev`, `population_variance`, `population_std_dev`, `geometric_mean`, `harmonic_mean`, `quadratic_mean`, `skewness`, `kurtosis`, `covariance`, `population_covariance`, `pearson_correlation`, `l1_norm`, `l2_norm`, `linf_norm`), 4th-order `OnlineMoments`, zero-alloc in-place/scratch order statistics & Hyndman-Fan type 8 quantiles, `ranks`/`ranks_into`, and owned `Data`.
- Reference accuracy tests, `@budget(max_heap_allocs: 0)` zero-allocation proofs, and `std.Tape` property/fuzz tests.
