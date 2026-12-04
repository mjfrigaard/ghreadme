# Call stacks

Most ghreadme functions are one plot or one file template, and they call
no other ghreadme functions. Three do more:
[`collect_git_commits()`](https://mjfrigaard.github.io/ghreadme/reference/collect_git_commits.md)
gathers GitHub activity,
[`gh_badges()`](https://mjfrigaard.github.io/ghreadme/reference/gh_badges.md)
builds badge links, and
[`who_am_i_gif()`](https://mjfrigaard.github.io/ghreadme/reference/who_am_i_gif.md)
writes an animated intro. This article shows how each one connects to
the helpers in `R/`.

The trees below come from
[`stackcallr`](https://mjfrigaard.github.io/stackcallr/).
`call_tree_dir()` parses the files in `R/` without running them.
`include_ns` adds the calls into `purrr`, `glue`, and `cli`.

## collect_git_commits()

[`collect_git_commits()`](https://mjfrigaard.github.io/ghreadme/reference/collect_git_commits.md)
sends each part of the `include` argument to its own internal helper.
Commits come from `.gh_collect_commits()`, which loops over the
repositories with `purrr`. Stars come from `.gh_collect_stars()`, and
issues and pull requests both come from `.gh_collect_search()`.

``` r

stackcallr::call_tree_dir("../R",
  root = "collect_git_commits",
  include_ns = c("purrr", "glue", "cli")
)
```

    █─collect_git_commits
    ├─█─.gh_collect_commits
    │ ├─map
    │ └─map_dfr
    ├─.gh_collect_stars
    └─.gh_collect_search

## gh_badges()

[`gh_badges()`](https://mjfrigaard.github.io/ghreadme/reference/gh_badges.md)
turns each badge name into a card path with `get_gh_badge()`. For
several badges it maps over them with
[`purrr::map_vec()`](https://purrr.tidyverse.org/reference/map.html);
for one badge it calls `get_gh_badge()` directly. `glue()` then writes
the Markdown image link.

``` r

stackcallr::call_tree_dir("../R",
  root = "gh_badges",
  include_ns = c("purrr", "glue", "cli")
)
```

    █─gh_badges
    ├─█─map_vec
    │ └─get_gh_badge
    ├─glue
    └─get_gh_badge

## who_am_i_gif()

[`who_am_i_gif()`](https://mjfrigaard.github.io/ghreadme/reference/who_am_i_gif.md)
writes one message for each argument with `glue()`, saves a `ggplot2`
frame for each message, and hands the frames to
[`make_gif()`](https://mjfrigaard.github.io/ghreadme/reference/make_gif.md).
Both functions stop with `cli_abort()`:
[`who_am_i_gif()`](https://mjfrigaard.github.io/ghreadme/reference/who_am_i_gif.md)
when `ggplot2` is missing, and
[`make_gif()`](https://mjfrigaard.github.io/ghreadme/reference/make_gif.md)
when `gifski` is missing or no frames were written.

``` r

stackcallr::call_tree_dir("../R",
  root = "who_am_i_gif",
  include_ns = c("purrr", "glue", "cli")
)
```

    █─who_am_i_gif
    ├─cli_abort
    ├─glue
    └─█─make_gif
      └─cli_abort
