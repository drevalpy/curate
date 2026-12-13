# drevalpy/curate: Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v0.3.0 - [2026-12-13]

### `Changed`

- The container installs drevalpy at `3fd65b9a`, the merge of [daisybio/drevalpy#600](https://github.com/daisybio/drevalpy/pull/600) into v2.

### `Added`

- `curves.h5ad` has the harmonized AUC: the layers `AUC_harmonized` and `AUC_harmonized_error` integrate every curve of a drug over one range, from the median of its curves' `min_concentration` to the median of their `max_concentration`, recorded in the `var` columns `auc_harmonized_low` and `auc_harmonized_high` (µM). With `--replicate_fits`, `uns["replicate_fits"]` has the columns `AUC_harmonized` and `AUC_harmonized_error`, each series over its drug's range.

## v0.2.0 - [2026-12-12]

### `Changed`

- Ported to the v2 curation CLI of drevalpy ([daisybio/drevalpy#596](https://github.com/daisybio/drevalpy/pull/596)): the modules run `drevalpy curation plan|fit-chunk|collect` with output paths as `--output`. The container installs drevalpy at `68a46d4d`, the merge of that pull request into v2.
- **Breaking:** parameter `--min_doses` is now `--min_concentrations`.
- **Breaking:** the well table has no `experiment` column any more. The optional columns `screen`, `culture`, `plate` and `date` place a series in the replicate hierarchy, and `assay`, `duration_h` and `seeding_density` describe it. A `--metadata` column may not be named like any of them.
- The plan directory handed to `DREVALPY_CURATECOLLECT` now always contains `series.parquet`.

### `Added`

- New curve layers `min_concentration`, `ic50_range`, `cov_pec50_slope` and `n_series` in `curves.h5ad`.
- `uns["replicate_fits"]` has the columns `culture` and `in_pooled_fit`.

## v0.1.1 - [2026-11-02]

### `Changed`

- The container installs drevalpy at `a8b969af`, the rebased tip of the v2 stack. The curation code is unchanged from `81437c08`, which is no longer on any branch.

## v0.1.0 - [2026-11-01]

Initial release of drevalpy/curate, created with the [nf-core](https://nf-co.re/) template.

### `Added`

- One screen per run: `--input` (CSV or Parquet well table), `--normalize` and `--metadata`.
- `DREVALPY_CURATEPLAN`: splits the screen into chunks of at most `--max_chunk_size` curves with `drevalpy curate plan`.
- `DREVALPY_CURATEFITCHUNK`: fits every chunk as its own single-core task with `drevalpy curate fit-chunk`, cached by chunk content so `-resume` only refits changed chunks.
- `DREVALPY_CURATECOLLECT`: assembles the fitted chunks into `curves.h5ad` with `drevalpy curate collect`.
- Parameters `--replicate_fits`, `--min_doses`, `--fit_speed` and `--max_chunk_size`.
- Fits reproducible across x86-64 nodes with AVX2 by pinning `OPENBLAS_CORETYPE=Haswell` and single-threaded BLAS.
- Retries with more memory and time for chunk fits and whole-screen steps.
- `Dockerfile` for the `ghcr.io/drevalpy/curate` container (drevalpy only), and a GitHub Actions workflow building it against the drevalpy ref the Dockerfile pins.
- `test` and `test_full` profiles and an nf-test pipeline test.

### `Fixed`

### `Dependencies`

| Dependency      | New version |
| --------------- | ----------- |
| `drevalpy`      | 2.0.0       |
| `curve-curator` | 0.6.0       |

### `Deprecated`
