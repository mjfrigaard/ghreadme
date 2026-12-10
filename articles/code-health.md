# Code health

## Tests

The unit tests (`testthat`) are in `tests/testthat/`, one test file for
each file in `R/`. The tests cover the plot functions (each returns a
ggplot or a plot object, and errors when the filters leave no commits),
[`collect_git_commits()`](https://mjfrigaard.github.io/ghreadme/reference/collect_git_commits.md),
[`gh_badges()`](https://mjfrigaard.github.io/ghreadme/reference/gh_badges.md),
[`make_gif()`](https://mjfrigaard.github.io/ghreadme/reference/make_gif.md),
and the
[`who_am_i()`](https://mjfrigaard.github.io/ghreadme/reference/who_am_i.md)
animations. A shared helper builds a fake commit tibble,
[`gh::gh()`](https://gh.r-lib.org/reference/gh.html) is mocked in the
[`collect_git_commits()`](https://mjfrigaard.github.io/ghreadme/reference/collect_git_commits.md)
tests so no test calls the GitHub API, and
[`Sys.sleep()`](https://rdrr.io/r/base/Sys.sleep.html) is mocked in the
animation tests. Tests skip when an optional plotting package is not
installed.

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> calendar_heatmap_plot: ........
#> collect_git_commits:
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> ..
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> ..
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> ..
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> .
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> .
#> Found 3 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> Fetching repo-fork ...
#> .
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> ..
#> Found 2 repos for 'mjfrigaard'.
#> Fetching repo-a ...
#> Fetching repo-b ...
#> ................
#> cumulative_line_plot: .......
#> gh_badges: .............
#> make_gif: .
#> ..
#> ..
#> ..
#> punchcard_plot: .....
#> scatter_density_plot: ........
#> so_rep: ........
#> spiral_heatmap_plot:
#> ..
#> ...
#> .
#> .
#> spiral_horizon_plot:
#> ..
#> ..
#> ..
#> .
#> spiral_points_plot:
#> ..
#> ..
#> ..
#> .
#> who_am_i_gif:
#> ..
#> .
#> .
#> .
#> .
#> who_am_i:
#> 👋 Hi, my name is Martin.
#> 👀 I like #rstats
#> 🌱 I'm learning about testing
#> 📦 I'm currently working on packages
#> 💞 I'd love to collaborate on open source
#> 📫 Want to connect? Use the badges below...
#> .
#> 👋 Hi, my name is Martin.
#> 👀 I like #rstats
#> 🌱 I'm learning about testing
#> 📦 I'm currently working on packages
#> 💞 I'd love to collaborate on open source
#> .
#> 👋 Hi, my name is Martin.
#> 👀 I like #rstats
#> 🌱 I'm learning about testing
#> 📦 I'm currently working on packages
#> 💞 I'd love to collaborate on open source
#> 📫 Want to connect? Use the badges below...
#> 1
#> 👋 Hi, my name is Martin.
#> 👀 I like #rstats
#> 🌱 I'm learning about testing
#> 📦 I'm currently working on packages
#> 💞 I'd love to collaborate on open source
#> .
#> 
#> ══ Failed ══════════════════════════════════════════════════════════════════════
#> ── 1. Failure ('test-who_am_i.R:34:3'): who_am_i connect = TRUE prints the conne
#> Expected `any(grepl("connect", out, ignore.case = TRUE))` to be TRUE.
#> Differences:
#> `actual`:   FALSE
#> `expected`: TRUE 
#> 
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> ghreadme Coverage: 83.42%
#> R/use_profile_readme_action.R: 0.00%
#> R/use_profile_readme.R: 0.00%
#> R/make_gif.R: 63.64%
#> R/collect_git_commits.R: 82.73%
#> R/scatter_density_plot.R: 85.94%
#> R/punchcard_plot.R: 90.00%
#> R/cumulative_line_plot.R: 91.49%
#> R/who_am_i.R: 92.31%
#> R/calendar_heatmap_plot.R: 93.18%
#> R/who_am_i_gif.R: 94.23%
#> R/spiral_horizon_plot.R: 97.30%
#> R/spiral_heatmap_plot.R: 97.50%
#> R/spiral_points_plot.R: 97.62%
#> R/gh_badges.R: 100.00%
#> R/so_badges.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>                          filename                 functions line value
#> 3       R/calendar_heatmap_plot.R     calendar_heatmap_plot   22     0
#> 16      R/calendar_heatmap_plot.R     calendar_heatmap_plot   47     0
#> 19      R/calendar_heatmap_plot.R     calendar_heatmap_plot   51     0
#> 49        R/collect_git_commits.R       collect_git_commits   68     0
#> 51        R/collect_git_commits.R       collect_git_commits   73     0
#> 52        R/collect_git_commits.R       collect_git_commits   74     0
#> 72        R/collect_git_commits.R       .gh_collect_commits  111     0
#> 82        R/collect_git_commits.R       .gh_collect_commits  124     0
#> 83        R/collect_git_commits.R       .gh_collect_commits  125     0
#> 85        R/collect_git_commits.R       .gh_collect_commits  128     0
#> 86        R/collect_git_commits.R       .gh_collect_commits  129     0
#> 123       R/collect_git_commits.R         .gh_collect_stars  184     0
#> 125       R/collect_git_commits.R         .gh_collect_stars  187     0
#> 126       R/collect_git_commits.R         .gh_collect_stars  188     0
#> 127       R/collect_git_commits.R         .gh_collect_stars  189     0
#> 128       R/collect_git_commits.R         .gh_collect_stars  190     0
#> 129       R/collect_git_commits.R         .gh_collect_stars  191     0
#> 130       R/collect_git_commits.R         .gh_collect_stars  192     0
#> 131       R/collect_git_commits.R         .gh_collect_stars  193     0
#> 132       R/collect_git_commits.R         .gh_collect_stars  194     0
#> 133       R/collect_git_commits.R         .gh_collect_stars  195     0
#> 153       R/collect_git_commits.R        .gh_collect_search  225     0
#> 154       R/collect_git_commits.R        .gh_collect_search  226     0
#> 158       R/collect_git_commits.R        .gh_collect_search  231     0
#> 159       R/collect_git_commits.R        .gh_collect_search  232     0
#> 160       R/collect_git_commits.R        .gh_collect_search  235     0
#> 169       R/collect_git_commits.R        .gh_collect_search  246     0
#> 186      R/cumulative_line_plot.R      cumulative_line_plot   22     0
#> 190      R/cumulative_line_plot.R      cumulative_line_plot   31     0
#> 192      R/cumulative_line_plot.R      cumulative_line_plot   34     0
#> 195      R/cumulative_line_plot.R      cumulative_line_plot   39     0
#> 249                  R/make_gif.R                  make_gif   49     0
#> 250                  R/make_gif.R                  make_gif   50     0
#> 251                  R/make_gif.R                  make_gif   51     0
#> 252                  R/make_gif.R                  make_gif   52     0
#> 253                  R/make_gif.R                  make_gif   53     0
#> 254                  R/make_gif.R                  make_gif   56     0
#> 255                  R/make_gif.R                  make_gif   57     0
#> 256                  R/make_gif.R                  make_gif   58     0
#> 272            R/punchcard_plot.R            punchcard_plot   19     0
#> 276            R/punchcard_plot.R            punchcard_plot   28     0
#> 278            R/punchcard_plot.R            punchcard_plot   31     0
#> 281            R/punchcard_plot.R            punchcard_plot   36     0
#> 312      R/scatter_density_plot.R      scatter_density_plot   25     0
#> 337      R/scatter_density_plot.R      scatter_density_plot   67     0
#> 363      R/scatter_density_plot.R      scatter_density_plot  107     0
#> 364      R/scatter_density_plot.R      scatter_density_plot  108     0
#> 365      R/scatter_density_plot.R      scatter_density_plot  110     0
#> 366      R/scatter_density_plot.R      scatter_density_plot  111     0
#> 367      R/scatter_density_plot.R      scatter_density_plot  112     0
#> 368      R/scatter_density_plot.R      scatter_density_plot  113     0
#> 371      R/scatter_density_plot.R      scatter_density_plot  116     0
#> 382       R/spiral_heatmap_plot.R       spiral_heatmap_plot   18     0
#> 422       R/spiral_horizon_plot.R       spiral_horizon_plot   18     0
#> 459        R/spiral_points_plot.R        spiral_points_plot   19     0
#> 498 R/use_profile_readme_action.R use_profile_readme_action   29     0
#> 499 R/use_profile_readme_action.R use_profile_readme_action   30     0
#> 500 R/use_profile_readme_action.R use_profile_readme_action   32     0
#> 501 R/use_profile_readme_action.R use_profile_readme_action   33     0
#> 502 R/use_profile_readme_action.R use_profile_readme_action   34     0
#> 503 R/use_profile_readme_action.R use_profile_readme_action   35     0
#> 504 R/use_profile_readme_action.R use_profile_readme_action   36     0
#> 505 R/use_profile_readme_action.R use_profile_readme_action   40     0
#> 506 R/use_profile_readme_action.R use_profile_readme_action   41     0
#> 507 R/use_profile_readme_action.R use_profile_readme_action   42     0
#> 508 R/use_profile_readme_action.R use_profile_readme_action   43     0
#> 509 R/use_profile_readme_action.R use_profile_readme_action   44     0
#> 510 R/use_profile_readme_action.R use_profile_readme_action   46     0
#> 511 R/use_profile_readme_action.R use_profile_readme_action   47     0
#> 512 R/use_profile_readme_action.R use_profile_readme_action   48     0
#> 513 R/use_profile_readme_action.R use_profile_readme_action   49     0
#> 514 R/use_profile_readme_action.R use_profile_readme_action   52     0
#> 515        R/use_profile_readme.R        use_profile_readme   42     0
#> 516        R/use_profile_readme.R        use_profile_readme   43     0
#> 517        R/use_profile_readme.R        use_profile_readme   44     0
#> 518        R/use_profile_readme.R        use_profile_readme   45     0
#> 519        R/use_profile_readme.R        use_profile_readme   46     0
#> 520        R/use_profile_readme.R        use_profile_readme   50     0
#> 521        R/use_profile_readme.R        use_profile_readme   51     0
#> 522        R/use_profile_readme.R        use_profile_readme   52     0
#> 523        R/use_profile_readme.R        use_profile_readme   54     0
#> 524        R/use_profile_readme.R        use_profile_readme   55     0
#> 525        R/use_profile_readme.R        use_profile_readme   56     0
#> 526        R/use_profile_readme.R        use_profile_readme   57     0
#> 527        R/use_profile_readme.R        use_profile_readme   58     0
#> 528        R/use_profile_readme.R        use_profile_readme   59     0
#> 529        R/use_profile_readme.R        use_profile_readme   60     0
#> 530        R/use_profile_readme.R        use_profile_readme   62     0
#> 531        R/use_profile_readme.R        use_profile_readme   63     0
#> 532        R/use_profile_readme.R        use_profile_readme   66     0
#> 533        R/use_profile_readme.R        use_profile_readme   67     0
#> 534        R/use_profile_readme.R        use_profile_readme   68     0
#> 535        R/use_profile_readme.R        use_profile_readme   69     0
#> 536        R/use_profile_readme.R        use_profile_readme   72     0
#> 537        R/use_profile_readme.R        use_profile_readme   73     0
#> 538        R/use_profile_readme.R        use_profile_readme   76     0
#> 540              R/who_am_i_gif.R              who_am_i_gif   46     0
#> 541              R/who_am_i_gif.R              who_am_i_gif   47     0
#> 542              R/who_am_i_gif.R              who_am_i_gif   48     0
#> 591                  R/who_am_i.R                 Sys.sleep    2     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                          | Coverage |
|:------------------------------|---------:|
| Total                         |   83.42% |
| R/calendar_heatmap_plot.R     |   93.18% |
| R/collect_git_commits.R       |   82.73% |
| R/cumulative_line_plot.R      |   91.49% |
| R/gh_badges.R                 |  100.00% |
| R/make_gif.R                  |   63.64% |
| R/punchcard_plot.R            |   90.00% |
| R/scatter_density_plot.R      |   85.94% |
| R/so_badges.R                 |  100.00% |
| R/spiral_heatmap_plot.R       |   97.50% |
| R/spiral_horizon_plot.R       |   97.30% |
| R/spiral_points_plot.R        |   97.62% |
| R/use_profile_readme_action.R |    0.00% |
| R/use_profile_readme.R        |    0.00% |
| R/who_am_i_gif.R              |   94.23% |
| R/who_am_i.R                  |   92.31% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename | functions | line | column | branch | label | value |
|:---|:---|---:|---:|---:|:---|---:|
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 21 | 5 | 1 | TRUE | 0 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 21 | 5 | 2 | FALSE | 12 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 28 | 3 | 1 | TRUE | 2 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 28 | 3 | 2 | FALSE | 3 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 31 | 3 | 1 | TRUE | 1 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 31 | 3 | 2 | FALSE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 34 | 3 | 1 | TRUE | 1 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 34 | 3 | 2 | FALSE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 37 | 3 | 1 | TRUE | 1 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 37 | 3 | 2 | FALSE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 39 | 3 | 1 | TRUE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 39 | 3 | 2 | FALSE | 0 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 40 | 14 | 1 | TRUE | 3 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 40 | 14 | 2 | FALSE | 1 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 47 | 11 | 1 | TRUE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 47 | 11 | 2 | FALSE | 0 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 48 | 18 | 1 | TRUE | 4 |
| R/calendar_heatmap_plot.R | calendar_heatmap_plot | 48 | 18 | 2 | FALSE | 0 |
| R/collect_git_commits.R | collect_git_commits | 67 | 5 | 1 | TRUE | 0 |
| R/collect_git_commits.R | collect_git_commits | 67 | 5 | 2 | FALSE | 44 |
| R/collect_git_commits.R | collect_git_commits | 73 | 5 | 1 | TRUE | 0 |
| R/collect_git_commits.R | collect_git_commits | 73 | 5 | 2 | FALSE | 0 |
| R/collect_git_commits.R | collect_git_commits | 79 | 3 | 1 | TRUE | 9 |
| R/collect_git_commits.R | collect_git_commits | 79 | 3 | 2 | FALSE | 2 |
| R/collect_git_commits.R | collect_git_commits | 83 | 5 | 1 | TRUE | 8 |
| R/collect_git_commits.R | collect_git_commits | 83 | 5 | 2 | FALSE | 1 |
| R/collect_git_commits.R | collect_git_commits | 89 | 3 | 1 | TRUE | 8 |
| R/collect_git_commits.R | collect_git_commits | 89 | 3 | 2 | FALSE | 3 |
| R/collect_git_commits.R | collect_git_commits | 92 | 3 | 1 | TRUE | 2 |
| R/collect_git_commits.R | collect_git_commits | 92 | 3 | 2 | FALSE | 9 |
| R/collect_git_commits.R | collect_git_commits | 95 | 3 | 1 | TRUE | 2 |
| R/collect_git_commits.R | collect_git_commits | 95 | 3 | 2 | FALSE | 9 |
| R/collect_git_commits.R | collect_git_commits | 98 | 3 | 1 | TRUE | 2 |
| R/collect_git_commits.R | collect_git_commits | 98 | 3 | 2 | FALSE | 9 |
| R/collect_git_commits.R | collect_git_commits | 103 | 3 | 1 | TRUE | 7 |
| R/collect_git_commits.R | collect_git_commits | 103 | 3 | 2 | FALSE | 4 |
| R/collect_git_commits.R | .gh_collect_commits | 111 | 28 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_commits | 111 | 28 | 2 | FALSE | 90 |
| R/collect_git_commits.R | .gh_collect_commits | 117 | 20 | 1 | TRUE | 15 |
| R/collect_git_commits.R | .gh_collect_commits | 117 | 20 | 2 | FALSE | 2 |
| R/collect_git_commits.R | .gh_collect_commits | 123 | 7 | 1 | TRUE | 2 |
| R/collect_git_commits.R | .gh_collect_commits | 123 | 7 | 2 | FALSE | 15 |
| R/collect_git_commits.R | .gh_collect_commits | 124 | 7 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_commits | 124 | 7 | 2 | FALSE | 17 |
| R/collect_git_commits.R | .gh_collect_commits | 125 | 7 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_commits | 125 | 7 | 2 | FALSE | 17 |
| R/collect_git_commits.R | .gh_collect_commits | 133 | 5 | 1 | TRUE | 2 |
| R/collect_git_commits.R | .gh_collect_commits | 133 | 5 | 2 | FALSE | 15 |
| R/collect_git_commits.R | .gh_collect_commits | 155 | 3 | 1 | TRUE | 1 |
| R/collect_git_commits.R | .gh_collect_commits | 155 | 3 | 2 | FALSE | 7 |
| R/collect_git_commits.R | .gh_collect_commits | 160 | 3 | 1 | TRUE | 1 |
| R/collect_git_commits.R | .gh_collect_commits | 160 | 3 | 2 | FALSE | 6 |
| R/collect_git_commits.R | .gh_collect_stars | 184 | 28 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_stars | 184 | 28 | 2 | FALSE | 28 |
| R/collect_git_commits.R | .gh_collect_stars | 186 | 3 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_stars | 186 | 3 | 2 | FALSE | 2 |
| R/collect_git_commits.R | .gh_collect_search | 222 | 28 | 1 | TRUE | 2 |
| R/collect_git_commits.R | .gh_collect_search | 222 | 28 | 2 | FALSE | 32 |
| R/collect_git_commits.R | .gh_collect_search | 225 | 3 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_search | 225 | 3 | 2 | FALSE | 4 |
| R/collect_git_commits.R | .gh_collect_search | 226 | 3 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_search | 226 | 3 | 2 | FALSE | 4 |
| R/collect_git_commits.R | .gh_collect_search | 235 | 12 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_search | 235 | 12 | 2 | FALSE | 4 |
| R/collect_git_commits.R | .gh_collect_search | 246 | 3 | 1 | TRUE | 0 |
| R/collect_git_commits.R | .gh_collect_search | 246 | 3 | 2 | FALSE | 4 |
| R/cumulative_line_plot.R | cumulative_line_plot | 21 | 5 | 1 | TRUE | 0 |
| R/cumulative_line_plot.R | cumulative_line_plot | 21 | 5 | 2 | FALSE | 20 |
| R/cumulative_line_plot.R | cumulative_line_plot | 27 | 3 | 1 | TRUE | 1 |
| R/cumulative_line_plot.R | cumulative_line_plot | 27 | 3 | 2 | FALSE | 4 |
| R/cumulative_line_plot.R | cumulative_line_plot | 30 | 3 | 1 | TRUE | 0 |
| R/cumulative_line_plot.R | cumulative_line_plot | 30 | 3 | 2 | FALSE | 5 |
| R/cumulative_line_plot.R | cumulative_line_plot | 33 | 3 | 1 | TRUE | 0 |
| R/cumulative_line_plot.R | cumulative_line_plot | 33 | 3 | 2 | FALSE | 5 |
| R/cumulative_line_plot.R | cumulative_line_plot | 36 | 3 | 1 | TRUE | 1 |
| R/cumulative_line_plot.R | cumulative_line_plot | 36 | 3 | 2 | FALSE | 4 |
| R/cumulative_line_plot.R | cumulative_line_plot | 38 | 3 | 1 | TRUE | 4 |
| R/cumulative_line_plot.R | cumulative_line_plot | 38 | 3 | 2 | FALSE | 0 |
| R/cumulative_line_plot.R | cumulative_line_plot | 39 | 14 | 1 | TRUE | 4 |
| R/cumulative_line_plot.R | cumulative_line_plot | 39 | 14 | 2 | FALSE | 0 |
| R/cumulative_line_plot.R | cumulative_line_plot | 53 | 3 | 1 | TRUE | 1 |
| R/cumulative_line_plot.R | cumulative_line_plot | 53 | 3 | 2 | FALSE | 3 |
| R/cumulative_line_plot.R | cumulative_line_plot | 71 | 3 | 1 | TRUE | 1 |
| R/cumulative_line_plot.R | cumulative_line_plot | 71 | 3 | 2 | FALSE | 3 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 1 | details | 3 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 2 | commit_lang | 2 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 3 | ptime | 2 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 4 | repo_lang | 2 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 5 | stats | 12 |
| R/gh_badges.R | get_gh_badge | 13 | 3 | 6 |  | 0 |
| R/gh_badges.R | gh_badges | 36 | 15 | 1 | default | 13 |
| R/gh_badges.R | gh_badges | 36 | 15 | 2 | dark | 5 |
| R/gh_badges.R | gh_badges | 36 | 15 | 3 | light | 2 |
| R/gh_badges.R | gh_badges | 36 | 15 | 4 |  | 0 |
| R/gh_badges.R | gh_badges | 41 | 3 | 1 | TRUE | 1 |
| R/gh_badges.R | gh_badges | 41 | 3 | 2 | FALSE | 19 |
| R/make_gif.R | make_gif | 48 | 3 | 1 | TRUE | 0 |
| R/make_gif.R | make_gif | 48 | 3 | 2 | FALSE | 8 |
| R/make_gif.R | make_gif | 49 | 5 | 1 | TRUE | 0 |
| R/make_gif.R | make_gif | 49 | 5 | 2 | FALSE | 0 |
| R/make_gif.R | make_gif | 66 | 3 | 1 | TRUE | 1 |
| R/make_gif.R | make_gif | 66 | 3 | 2 | FALSE | 7 |
| R/make_gif.R | make_gif | 71 | 3 | 1 | TRUE | 1 |
| R/make_gif.R | make_gif | 71 | 3 | 2 | FALSE | 6 |
| R/punchcard_plot.R | punchcard_plot | 18 | 5 | 1 | TRUE | 0 |
| R/punchcard_plot.R | punchcard_plot | 18 | 5 | 2 | FALSE | 15 |
| R/punchcard_plot.R | punchcard_plot | 24 | 3 | 1 | TRUE | 1 |
| R/punchcard_plot.R | punchcard_plot | 24 | 3 | 2 | FALSE | 4 |
| R/punchcard_plot.R | punchcard_plot | 27 | 3 | 1 | TRUE | 0 |
| R/punchcard_plot.R | punchcard_plot | 27 | 3 | 2 | FALSE | 5 |
| R/punchcard_plot.R | punchcard_plot | 30 | 3 | 1 | TRUE | 0 |
| R/punchcard_plot.R | punchcard_plot | 30 | 3 | 2 | FALSE | 5 |
| R/punchcard_plot.R | punchcard_plot | 33 | 3 | 1 | TRUE | 1 |
| R/punchcard_plot.R | punchcard_plot | 33 | 3 | 2 | FALSE | 4 |
| R/punchcard_plot.R | punchcard_plot | 35 | 3 | 1 | TRUE | 4 |
| R/punchcard_plot.R | punchcard_plot | 35 | 3 | 2 | FALSE | 0 |
| R/punchcard_plot.R | punchcard_plot | 36 | 14 | 1 | TRUE | 4 |
| R/punchcard_plot.R | punchcard_plot | 36 | 14 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 24 | 5 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 24 | 5 | 2 | FALSE | 21 |
| R/scatter_density_plot.R | scatter_density_plot | 31 | 3 | 1 | TRUE | 2 |
| R/scatter_density_plot.R | scatter_density_plot | 31 | 3 | 2 | FALSE | 5 |
| R/scatter_density_plot.R | scatter_density_plot | 37 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 37 | 3 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 40 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 40 | 3 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 43 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 43 | 3 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 46 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 46 | 3 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 50 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 50 | 3 | 2 | FALSE | 3 |
| R/scatter_density_plot.R | scatter_density_plot | 66 | 3 | 1 | TRUE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 66 | 3 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 67 | 14 | 1 | TRUE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 67 | 14 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 85 | 19 | 1 | TRUE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 85 | 19 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 86 | 19 | 1 | TRUE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 86 | 19 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 87 | 5 | 1 | TRUE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 87 | 5 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 89 | 12 | 1 | TRUE | 3 |
| R/scatter_density_plot.R | scatter_density_plot | 89 | 12 | 2 | FALSE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 99 | 3 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 99 | 3 | 2 | FALSE | 3 |
| R/scatter_density_plot.R | scatter_density_plot | 106 | 3 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 106 | 3 | 2 | FALSE | 4 |
| R/scatter_density_plot.R | scatter_density_plot | 107 | 5 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 107 | 5 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 110 | 16 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 110 | 16 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 111 | 21 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 111 | 21 | 2 | FALSE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 114 | 10 | 1 | TRUE | 1 |
| R/scatter_density_plot.R | scatter_density_plot | 114 | 10 | 2 | FALSE | 3 |
| R/scatter_density_plot.R | scatter_density_plot | 115 | 5 | 1 | TRUE | 0 |
| R/scatter_density_plot.R | scatter_density_plot | 115 | 5 | 2 | FALSE | 1 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 17 | 5 | 1 | TRUE | 0 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 17 | 5 | 2 | FALSE | 35 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 23 | 3 | 1 | TRUE | 2 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 23 | 3 | 2 | FALSE | 3 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 26 | 3 | 1 | TRUE | 1 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 26 | 3 | 2 | FALSE | 4 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 29 | 3 | 1 | TRUE | 1 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 29 | 3 | 2 | FALSE | 4 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 32 | 3 | 1 | TRUE | 1 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 32 | 3 | 2 | FALSE | 4 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 39 | 3 | 1 | TRUE | 4 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 39 | 3 | 2 | FALSE | 0 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 40 | 14 | 1 | TRUE | 3 |
| R/spiral_heatmap_plot.R | spiral_heatmap_plot | 40 | 14 | 2 | FALSE | 1 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 17 | 5 | 1 | TRUE | 0 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 17 | 5 | 2 | FALSE | 25 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 23 | 3 | 1 | TRUE | 2 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 23 | 3 | 2 | FALSE | 3 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 26 | 3 | 1 | TRUE | 1 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 26 | 3 | 2 | FALSE | 4 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 29 | 3 | 1 | TRUE | 1 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 29 | 3 | 2 | FALSE | 4 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 32 | 3 | 1 | TRUE | 1 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 32 | 3 | 2 | FALSE | 4 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 39 | 3 | 1 | TRUE | 4 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 39 | 3 | 2 | FALSE | 0 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 40 | 14 | 1 | TRUE | 3 |
| R/spiral_horizon_plot.R | spiral_horizon_plot | 40 | 14 | 2 | FALSE | 1 |
| R/spiral_points_plot.R | spiral_points_plot | 18 | 5 | 1 | TRUE | 0 |
| R/spiral_points_plot.R | spiral_points_plot | 18 | 5 | 2 | FALSE | 30 |
| R/spiral_points_plot.R | spiral_points_plot | 24 | 3 | 1 | TRUE | 2 |
| R/spiral_points_plot.R | spiral_points_plot | 24 | 3 | 2 | FALSE | 3 |
| R/spiral_points_plot.R | spiral_points_plot | 27 | 3 | 1 | TRUE | 1 |
| R/spiral_points_plot.R | spiral_points_plot | 27 | 3 | 2 | FALSE | 4 |
| R/spiral_points_plot.R | spiral_points_plot | 30 | 3 | 1 | TRUE | 1 |
| R/spiral_points_plot.R | spiral_points_plot | 30 | 3 | 2 | FALSE | 4 |
| R/spiral_points_plot.R | spiral_points_plot | 33 | 3 | 1 | TRUE | 1 |
| R/spiral_points_plot.R | spiral_points_plot | 33 | 3 | 2 | FALSE | 4 |
| R/spiral_points_plot.R | spiral_points_plot | 40 | 3 | 1 | TRUE | 4 |
| R/spiral_points_plot.R | spiral_points_plot | 40 | 3 | 2 | FALSE | 0 |
| R/spiral_points_plot.R | spiral_points_plot | 41 | 14 | 1 | TRUE | 3 |
| R/spiral_points_plot.R | spiral_points_plot | 41 | 14 | 2 | FALSE | 1 |
| R/use_profile_readme_action.R | use_profile_readme_action | 33 | 3 | 1 | TRUE | 0 |
| R/use_profile_readme_action.R | use_profile_readme_action | 33 | 3 | 2 | FALSE | 0 |
| R/use_profile_readme.R | use_profile_readme | 43 | 3 | 1 | TRUE | 0 |
| R/use_profile_readme.R | use_profile_readme | 43 | 3 | 2 | FALSE | 0 |
| R/use_profile_readme.R | use_profile_readme | 72 | 3 | 1 | TRUE | 0 |
| R/use_profile_readme.R | use_profile_readme | 72 | 3 | 2 | FALSE | 0 |
| R/who_am_i_gif.R | who_am_i_gif | 45 | 3 | 1 | TRUE | 0 |
| R/who_am_i_gif.R | who_am_i_gif | 45 | 3 | 2 | FALSE | 5 |
| R/who_am_i_gif.R | who_am_i_gif | 59 | 3 | 1 | TRUE | 4 |
| R/who_am_i_gif.R | who_am_i_gif | 59 | 3 | 2 | FALSE | 1 |
| R/who_am_i.R | who_am_i | 36 | 3 | 1 | TRUE | 2 |
| R/who_am_i.R | who_am_i | 36 | 3 | 2 | FALSE | 2 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/ghreadme/articles/code-complexity.md)
covers the size and complexity of the code.
