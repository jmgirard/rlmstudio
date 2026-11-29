This release fixes the test error in the CRAN checks of 0.4.0 on r-devel-windows-x86_64 and r-oldrel-windows-x86_64. The test assumed that `curl::curl_echo()` starts its server on 0.0.0.0, which curl 8.2.0 changed to 127.0.0.1.

## R CMD check results

0 errors | 0 warnings | 0 notes

## Test environments

* local macOS 27.2.1, R 4.6.2
* GitHub Actions: macOS (release), Windows (release), Ubuntu (release, oldrel-1)
* win-builder (devel and release)

## Reverse dependencies

There are currently no downstream dependencies for this package.
