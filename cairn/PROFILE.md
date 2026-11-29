Zotero collection: rlmstudio

# Profile

## Verify

- After roxygen changes: `Rscript -e 'devtools::document()'`, which must leave no diff.
- After code changes: `Rscript -e 'devtools::test()'` clean.
- Generated files are never hand-edited: `NAMESPACE`, `man/`, and `data/*.rda` regenerate from roxygen and `data-raw/` scripts.
- README.md is knitted from README.Rmd; when they are out of sync, run `devtools::build_readme()` and commit.
- `pkgdown::check_pkgdown()` passes, which catches exports missing from `_pkgdown.yml`.
- New top-level files have `.Rbuildignore` entries.
- At review: `Rscript -e 'devtools::check()'` with 0 errors and 0 warnings, and a reason for each NOTE.

## Changelog

`NEWS.md`. Add a bullet under the development-version heading for each user-visible change, with no internal work numbers.

## Release

A CRAN release, which the user submits:
- Choose the version (patch, minor, or major) from `NEWS.md`; before 1.0, follow the conventions in `cairn/DESIGN.md`.
- Retitle the development heading in `NEWS.md` to the version, group the entries, and prune noise.
- Do the live run first: the four steps of `data-raw/README.md` (server start, live tests, cassettes, vignette knit).
- Verify locally: `devtools::document()` (no diff), `devtools::test()` and `devtools::check()` clean, `devtools::build_readme()`, `pkgdown::check_pkgdown()`, and `urlchecker::url_check()`.
- Run wide checks as needed: `devtools::check_win_devel()` or R-hub, and `revdepcheck` if the package has dependents.
- Update `cran-comments.md` in the short form `usethis::use_cran_comments()` produces: check results with counts, one line per NOTE, the test environments, and the revdep summary.
- Bump `Version:` in DESCRIPTION.
- Hand off to the user: `devtools::submit_cran()`, confirm the CRAN email, then `usethis::use_github_release()` and `usethis::use_dev_version()`.
