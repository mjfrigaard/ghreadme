# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> ghreadme (R pkg)
#> Source:     16 files, 842 SLOC, 41% comments
#> Tests:      test:code 0.87, 6/20 functions never named in tests
#> Complexity: 20.1 per 100 SLOC; top 20% of files hold 64%
#> Hotspot:    scatter_density_plot.R (42)
#> DRYness:    0.82
#> Untested:   .gh_collect_commits, .gh_collect_stars, .gh_collect_search, use_profile_readme, use_profile_readme_action, get_gh_badge
#> Flags:      none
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

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `scatter_density_plot.R` sits near the top because it holds
[`scatter_density_plot()`](https://mjfrigaard.github.io/ghreadme/reference/scatter_density_plot.md),
which validates the `x` and `y` axes, filters by repo and date, picks a
scale for each axis type, and then branches on the three plot types
(ggplot, plotly, and density).

| File | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:---|---:|---:|---:|---:|---:|
| scatter_density_plot.R | 94 | 18 | 42 | 44.7 | 0.83 |
| collect_git_commits.R | 178 | 60 | 38 | 21.3 | 0.78 |
| calendar_heatmap_plot.R | 64 | 13 | 16 | 25.0 | 0.85 |
| cumulative_line_plot.R | 65 | 15 | 13 | 20.0 | 0.81 |
| punchcard_plot.R | 58 | 11 | 10 | 17.2 | 0.83 |
| spiral_points_plot.R | 58 | 13 | 10 | 17.2 | 0.81 |
| spiral_heatmap_plot.R | 56 | 11 | 10 | 17.9 | 0.80 |
| spiral_horizon_plot.R | 51 | 12 | 10 | 19.6 | 0.82 |
| make_gif.R | 34 | 42 | 7 | 20.6 | 0.80 |
| use_profile_readme.R | 40 | 31 | 5 | 12.5 | 0.84 |
| who_am_i_gif.R | 70 | 36 | 3 | 4.3 | 0.86 |
| use_profile_readme_action.R | 25 | 23 | 2 | 8.0 | 0.85 |
| gh_badges.R | 23 | 26 | 2 | 8.7 | 0.74 |
| who_am_i.R | 16 | 22 | 1 | 6.2 | 0.78 |
| so_badges.R | 8 | 11 | 0 | 0.0 | 0.84 |
| ghreadme-package.R | 2 | 4 | 0 | 0.0 | 1.00 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `.gh_collect_commits`
- `.gh_collect_stars`
- `.gh_collect_search`
- `use_profile_readme`
- `use_profile_readme_action`
- `get_gh_badge`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/ghreadme/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
