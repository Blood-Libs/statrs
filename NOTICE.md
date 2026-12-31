# Third-Party Notices

This package is a pure Blood implementation ported from and numerically aligned
with **`statrs` 0.19.1**:

- **Upstream project:** `statrs-dev/statrs` (https://github.com/statrs-dev/statrs)
- **Version:** `0.19.1` (VCS commit `4775e876d0d6d1c46ef4dada162fc001a7ebea0e`)
- **Original author:** Michael Ma and contributors
- **License:** MIT License

Algorithms ported from upstream `statrs` and standard numerical references cited
therein include:

- Lanczos Gamma approximation (Pugh, 2004) and Euler reflection formula
- Regularized incomplete gamma series and continued fractions with safeguarded
  Newton-Raphson inversion
- Bernardo's Algorithm AS 103 for `digamma` and Newton inversion for `inv_digamma`
- Minimax piecewise rational Chebyshev approximations with Halley refinement for
  `erf_inv` and `erfc_inv`
- Lentz continued fraction for `beta_reg` and Algorithm AS 64 / AS 109 / Remark
  AS R83 for `inv_beta_reg`
- Single-pass Welford / Pebay (2008) central moment accumulators and Hyndman-Fan
  type 8 quantile estimation
