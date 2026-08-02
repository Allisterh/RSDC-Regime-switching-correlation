## Submission

This is an update of the package already on CRAN (current version 1.1-2,
published 2025-09-03) to version 1.7-0. The main changes since 1.1-2 are:

* Datasets `greenbrown`, `mccc`, and `ff5ind` (used by the examples and the
  companion article).
* A C++ (Rcpp/RcppArmadillo) Hamilton filter, validated against a pure-R
  reference to ~1e-8.
* An `"rsdc_fit"` S3 interface (print/summary/coef/logLik/nobs/vcov/confint/
  predict/simulate/plot), numerical and bootstrap standard errors, multi-step
  forecasts, uncertainty bands, Viterbi decoding, and broom/ggplot2 methods.
* A canonical partial-correlation (Joe, 2006) reparameterization and a
  reparameterized global search that makes maximum-likelihood estimation
  feasible at higher cross-sectional dimensions, plus `rsdc_starts()` warm
  starts and a multi-start replication diagnostic.

See NEWS.md for the full history.

## Test environments
* Local: macOS Tahoe 26.5, R 4.5.2, aarch64 (source tarball, --as-cran)
* win-builder: R release and R devel (results to be confirmed at submission)
* R-hub: Windows, Ubuntu (R devel) (results to be confirmed at submission)

## R CMD check results
0 errors | 1 warning | 0 notes

The warning is not raised by package code. It comes from R's own header
`R_ext/Boolean.h`, which suppresses `-Wfixed-enum-extension` for Apple clang
via `#pragma clang diagnostic ignored`. On this machine the C++ compiler
(Apple clang 21.0.0) no longer recognises that warning group, whereas the R
installation was built with Apple clang 16.0.0, so the pragma itself triggers
`-Wunknown-warning-option`. The package's `src/` contains no pragmas and no
enum declarations; the diagnostic disappears when the compiler matches the
one R was built with, as on CRAN's build machines.

## Reverse dependencies
There are no reverse dependencies on CRAN.

## Notes for the maintainer
* The package contains compiled code (Rcpp/RcppArmadillo). A local clang build
  may emit a `-Wfixed-enum-extension` warning that originates in R's own headers
  (Boolean.h), not in package code; it does not appear on CRAN's build machines.
* Examples that estimate a model are wrapped in \donttest{} to keep check times
  short; the full suite runs locally and on the CI environments above.
