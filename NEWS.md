<!-- NEWS.md is maintained by https://fledge.cynkra.com, contributors should not edit this file -->

# embr 1.1.0.9009

- Internal changes only.


# embr 1.1.0.9008

- Same as previous version.


# embr 1.1.0.9007

## Features

- Breaking change: Rename median to estimate and add sd argument in posterior_predictive_check() (#154, #155).

## Breaking changes

- Breaking change: Rename median to estimate and add sd argument in posterior_predictive_check() (#154, #155).


# embr 1.1.0.9006

- Same as previous version.


# embr 1.1.0.9005

## Features

- Add sd argument to coef() and predict() to return the standard deviation (#152, #153).


# embr 1.1.0.9004

- Internal changes only.


# embr 1.1.0.9003

- Same as previous version.


# embr 1.1.0.9002

- Internal changes only.


# embr 1.1.0.9001

- Fix `plot_data()` plots: unquote `x` and `y` to use data columns (#138).


# embr 1.1.0.9000

- Merge pull request #124 from poissonconsulting/add-perc-divergent.

  Add option for analysis mode for perc divergent


# embr 1.1.0

## Breaking changes

- `coef(simplify = FALSE)` is defunct (#120). `simplify` must now be `TRUE`,
  which is also the new default; passing `FALSE` raises an error.

## New features

- `coef()` methods gain a `directional_information` argument (#117). When
  `TRUE`, the `svalue` column for a Bayesian analysis is calculated with
  `extras::directional_information()` rather than `extras::svalue()`. The
  column keeps the name `svalue` either way, and output for a frequentist
  analysis is unchanged. The default is currently `FALSE` and will change to
  `TRUE` in a future release, so a Bayesian analysis that does not set the
  argument explicitly emits a deprecation warning.

## Documentation

- `analyse()`, `model()` and `predict()` documentation rewritten, and articles
  added covering analysis and prediction (#112).

## Internal

- Internal calls use `get_model()` and `model(code = )` in place of the
  deprecated `model(x = <mb_analysis>)` and `model(x = <string>)` paths (#131).
- Dev-version bumping automated with fledge (#113).
- CI standardized on the organisation's reusable workflows (#115, #118, #121).
- Source formatted with air (#119).
- Test fixes for snapshot stability and the `mcmcr::zero()` to `fill_all()`
  rename (#127).


# embr 1.0.0

- Merge pull request #111 from poissonconsulting/update-sensitivity.

  Add `add_sensitivity()` and extend `sensitivity()` with param_type and new options to control CJS-distance cutoff for detecting prior and likelihood sensitivity.

- Merge pull request #110 from poissonconsulting/add-codeowners.

  Add CODEOWNERS assigning @joethorley


# embr 0.2.0.9001

- Use word boundaries in log_lik detection to avoid partial matches.


# embr 0.2.0.9000

- Merge pull request #103 from poissonconsulting/joethorley/issue102.

- Merge pull request #100 from poissonconsulting/joethorley/issue99.

- Merge pull request #94 from poissonconsulting/sensitivity.


# embr 0.2.0

- Add `sensitivity()` function to summarize powerscaled sensitivity analysis for reports.

# embr 0.1.1

- Add functions to do powerscaling sensitivity analyses on `mb_analysis` objects, using the `priorsense` package.

# embr 0.1.0

- Add `stan_engine` argument to `analyse()` and methods to allow setting cmdstan engine and implementation of cmdstanr features via methods in `smbr2` package. 
- Add `seed` and `niters_warmup` arguments to `analyse()` and methods so that can be used by `smbr` and `smbr2`. 
- Pass `...` to `analyse_data()` and `analyse1()` to allow additional arguments to be passed to cmdstanr functions. 

# embr 0.0.1.9038

- Remove `logLik` and `IC` columns from glance output.

# embr 0.0.1.9037

## Features

- Add `get_analysis_mode()` function to get current package options

# embr 0.0.1.9036

## Features

- Implement `"pmb_code"` class to support a strict subset of the nimble language (#64).

- `check_model_pars()` returns `derived` (#62).

## Chore

- `engine = "jags"`.

- Use raw GitHub file.

- Get JAGS.exe from S3 bucket.

- Relax test.


# embr 0.0.1.9035

- Remove `param_type` and `scalar` arguments from `pars.character()` and `pars.mb_code()` and `scalar` from `pars.model()` and add `"raw"` parameter type to `pars.mb_model()` and pars.mb_analysis().


# embr 0.0.1.9034

- Set default value of `new_expr_vec` to be `getOption("mb.new_expr_vec", FALSE)`
- Add `new_expr_vec = FALSE` to `predict()`.


# embr 0.0.1.9033

- Automatically wrap new expression if more than one.
- Set `new_expr_vec` to be flag that FALSE by default.
- Add `new_expr = FALSE` argument to mcmc_derive.mb_analyses.


# embr 0.0.1.9032

- `mcmc_derive()` and `mcmc_derive_data()` no longer vectorize new expression by default
- Rename from mbr to embr.
- `posterior_predictive_check()` now gives zeros by default.
- soft deprecated `plot_data()`.
- make `pars.character()` internal only.


# embr 0.0.1.9031

- Added `ref_fun2` argument.

- Added random_effects argument to predict etc to control random effects.

- Merge pull request #30 from poissonconsulting/changes_to_actions.

Updating R CMD check Actions

- Merge pull request #29 from poissonconsulting/chkor.

replace chkor

- Added zeros = FALSE argument to posterior_predictive_check() and type = NULL to residuals and simulate residuals.

- Remove zeros from posterior predictive checks.

- No longer export mcmc packages.

- Merge branch 'master' of github.com:poissonconsulting/embr.


- Renamed `resample_residuals()` to `simulate_residuals()`.

- Added resample residuals which alters residual code!


# embr 0.0.1.9030

- Added `posterior_predictive_check()`.


# embr 0.0.1.9029

- fix up simplify = TRUE
- add `deltaIC` to `glance()`


- add split and bound to rhat and converged
- add `deltaIC` to `glance()`
- add `marginalize_random_effects` argument to `data_set`
- numericize difftime values as cause problems for STAN
- `set_analysis_mode()` now ensures all options are set unless `mode = "reset"`
and `rhat` has been decreased from `1.1` to `1.05` for report mode and from `1.05` to `1.01` for paper mode.
- `parameters()` now returns `character(0)` as opposed to `NULL` if no parameters.
- Rename `derive()` and `derive_data()` to `mcmc_derive()` and `mcmc_derive_data()`.
- Moved `pow()` to `mcmcderive` package.

# embr 0.0.1

- Added a `NEWS.md` file to track changes to the package.
