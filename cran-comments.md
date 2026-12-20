# CRAN submission comments - SWORD 0.1.1

This is an update of SWORD 0.1.0 (on CRAN since 2026-10-29).

* As requested at the first submission, the reference to the SWORD paper in
  the Description field now has the form `authors (year) "title" <doi:...>`,
  with the title in double quotes. The paper was published online on
  2026-12-14 (<doi:10.1007/s11634-026-00719-z>); CITATION, README, vignette
  and help pages cite it with the DOI as well.
* Bug fixes: `predict()` with missing values in `newdata` (an infinite loop
  for numeric-only models), argument validation (misspelled options were
  silently replaced by another option), the Random-gamma draw when only two
  predictor columns are available, the sign of the intercept printed by
  `plot_tors_text()` on the original scale, and the handling of trees that
  cannot be grown (an error when no tree can be grown; a user's time limit
  is no longer cancelled).
* New function `VI_permutation()` and individual conditional expectation
  curves in `pdp_sword()`.
* Split coefficients are now stored as sparse matrices (the package now
  imports 'Matrix'); tree growth is about 40% faster. Fitted models and
  predictions are identical to those of version 0.1.0.

## R CMD check results

0 errors | 0 warnings | 0 notes

## Test environments

| Platform | R version | Result |
|---|---|---|
| Windows 11 (local, `--as-cran`) | R 4.5.3 ucrt | 0 errors, 0 warnings, 0 notes |
| Windows (win-builder) | R-release (4.6.2 ucrt) | Status: OK |
| Windows (win-builder) | R-devel (2026-12-18 r91115 ucrt) | Status: OK |

## Reverse dependencies

None.
