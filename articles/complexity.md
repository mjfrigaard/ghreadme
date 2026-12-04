# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                         | Flag when        |
|:-------------------------|:------------------------------|:-----------------|
| Source files             | 16                            |                  |
| Source lines of code     | 842                           |                  |
| Comment %                | 41                            | \< 15            |
| Test:Code                | 0.87                          | \< 0.5           |
| Untested functions       | 6/20                          | \> 30%           |
| Complexity per 100 SLOC  | 20.1                          |                  |
| Top 20% complexity share | 64%                           |                  |
| Most complex file        | `scatter_density_plot.R` (42) | complexity \> 60 |
| Files over 300 SLOC      | 0                             | \> 0             |
| DRYness                  | 0.82                          | \< 0.6           |

Flags: none.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File                    | Code | Comments | Complexity | DRYness |
|:------------------------|-----:|---------:|-----------:|--------:|
| scatter_density_plot.R  |   94 |       18 |         42 |    0.83 |
| collect_git_commits.R   |  178 |       60 |         38 |    0.78 |
| calendar_heatmap_plot.R |   64 |       13 |         16 |    0.85 |
| cumulative_line_plot.R  |   65 |       15 |         13 |    0.81 |
| punchcard_plot.R        |   58 |       11 |         10 |    0.83 |
| spiral_points_plot.R    |   58 |       13 |         10 |    0.81 |
| spiral_heatmap_plot.R   |   56 |       11 |         10 |    0.80 |
| spiral_horizon_plot.R   |   51 |       12 |         10 |    0.82 |
| make_gif.R              |   34 |       42 |          7 |    0.80 |
| use_profile_readme.R    |   40 |       31 |          5 |    0.84 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `.gh_collect_commits`
- `.gh_collect_stars`
- `.gh_collect_search`
- `use_profile_readme`
- `use_profile_readme_action`
- `get_gh_badge`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
