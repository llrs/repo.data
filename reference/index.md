# Package index

## Utilities

Functions useful for package developers and maintainers as well as users

- [`cran_date()`](https://repo.data.llrs.dev/reference/cran_date.md)
  [`cran_session()`](https://repo.data.llrs.dev/reference/cran_date.md)
  : Estimate CRAN's date of packages
- [`cran_doom()`](https://repo.data.llrs.dev/reference/cran_doom.md) :
  Calculate time till packages are archived
- [`cran_snapshot()`](https://repo.data.llrs.dev/reference/cran_snapshot.md)
  : Check CRAN package state on any given date
- [`duplicated_alias()`](https://repo.data.llrs.dev/reference/duplicated_alias.md)
  : Report duplicated alias
- [`package_date()`](https://repo.data.llrs.dev/reference/package_date.md)
  : Find earliest date of compatibility
- [`package_repos()`](https://repo.data.llrs.dev/reference/package_repos.md)
  : Package dependencies to repositories
- [`repos_dependencies()`](https://repo.data.llrs.dev/reference/repos_dependencies.md)
  : Tidy dependencies
- [`update_dependencies()`](https://repo.data.llrs.dev/reference/update_dependencies.md)
  : Upgradable versions

## About R

Functions for exploring base R

- [`base_alias()`](https://repo.data.llrs.dev/reference/base_alias.md) :
  Base R's alias
- [`base_links()`](https://repo.data.llrs.dev/reference/base_links.md) :
  Base R's links

### R help pages

Explore the relationship between alias, pages and packages

- [`base_help_cliques()`](https://repo.data.llrs.dev/reference/base_help_cliques.md)
  : Help pages with cliques
- [`base_help_pages_not_linked()`](https://repo.data.llrs.dev/reference/base_help_pages_not_linked.md)
  : Help pages without links
- [`base_help_pages_wo_links()`](https://repo.data.llrs.dev/reference/base_help_pages_wo_links.md)
  : Help pages not linked from base R
- [`base_targets_links()`](https://repo.data.llrs.dev/reference/base_targets_links.md)
  : Links between help pages by target
- [`base_pages_links()`](https://repo.data.llrs.dev/reference/base_pages_links.md)
  : Links between help pages by page
- [`base_pkges_links()`](https://repo.data.llrs.dev/reference/base_pkges_links.md)
  : Links between help pages by package
- [`os_alias`](https://repo.data.llrs.dev/reference/os_alias.md) : Base
  R OS specific alias

## About CRAN

Functions for exploring CRAN

- [`alias()`](https://repo.data.llrs.dev/reference/alias.md) : Links
- [`links()`](https://repo.data.llrs.dev/reference/links.md) : Links
- [`cran_alias()`](https://repo.data.llrs.dev/reference/cran_alias.md) :
  CRAN's alias
- [`cran_links()`](https://repo.data.llrs.dev/reference/cran_links.md) :
  CRAN's links
- [`cran_actions()`](https://repo.data.llrs.dev/reference/cran_actions.md)
  : Look at the CRAN actions db
- [`cran_archive()`](https://repo.data.llrs.dev/reference/cran_archive.md)
  : Retrieve CRAN archive
- [`cran_comments()`](https://repo.data.llrs.dev/reference/cran_comments.md)
  : CRAN comments
- [`cran_date()`](https://repo.data.llrs.dev/reference/cran_date.md)
  [`cran_session()`](https://repo.data.llrs.dev/reference/cran_date.md)
  : Estimate CRAN's date of packages
- [`cran_doom()`](https://repo.data.llrs.dev/reference/cran_doom.md) :
  Calculate time till packages are archived
- [`cran_issues()`](https://repo.data.llrs.dev/reference/cran_issues.md)
  : CRAN issues
- [`cran_maintainers()`](https://repo.data.llrs.dev/reference/cran_maintainers.md)
  : Tidy information about maintainers
- [`cran_snapshot()`](https://repo.data.llrs.dev/reference/cran_snapshot.md)
  : Check CRAN package state on any given date
- [`cran_version()`](https://repo.data.llrs.dev/reference/cran_version.md)
  : Install a specific version of a package

### CRAN help pages

Explore the relationship between alias, pages and packages

- [`cran_help_cliques()`](https://repo.data.llrs.dev/reference/cran_help_cliques.md)
  : Help pages with cliques
- [`cran_help_pages_links_wo_deps()`](https://repo.data.llrs.dev/reference/cran_help_pages_links_wo_deps.md)
  : Links without dependencies
- [`cran_help_pages_not_linked()`](https://repo.data.llrs.dev/reference/cran_help_pages_not_linked.md)
  : Help pages without links
- [`cran_help_pages_wo_links()`](https://repo.data.llrs.dev/reference/cran_help_pages_wo_links.md)
  : Help pages not linked
- [`cran_targets_links()`](https://repo.data.llrs.dev/reference/cran_targets_links.md)
  : Links between help pages by target
- [`cran_pages_links()`](https://repo.data.llrs.dev/reference/cran_pages_links.md)
  : Links between help pages by page
- [`cran_pkges_links()`](https://repo.data.llrs.dev/reference/cran_pkges_links.md)
  : Links between help pages by package

## About Bioconductor

Functions for exploring Bioconductor

- [`bioc_cran_archived()`](https://repo.data.llrs.dev/reference/bioc_cran_archived.md)
  : Bioconductor packages using CRAN archived packages

## About arbitrary repositories

Explore packages, session and the relationship with multiple
repositories

- [`package_date()`](https://repo.data.llrs.dev/reference/package_date.md)
  : Find earliest date of compatibility
- [`package_date_actions()`](https://repo.data.llrs.dev/reference/package_date_actions.md)
  : Package dates
- [`package_repos()`](https://repo.data.llrs.dev/reference/package_repos.md)
  : Package dependencies to repositories
- [`repos_dependencies()`](https://repo.data.llrs.dev/reference/repos_dependencies.md)
  : Tidy dependencies
- [`package_dependencies()`](https://repo.data.llrs.dev/reference/package_dependencies.md)
  : Find current installations
- [`update_dependencies()`](https://repo.data.llrs.dev/reference/update_dependencies.md)
  : Upgradable versions
- [`cran_doom()`](https://repo.data.llrs.dev/reference/cran_doom.md) :
  Calculate time till packages are archived

## Miscelania

Utilities for working with this package

- [`clean_cache()`](https://repo.data.llrs.dev/reference/clean_cache.md)
  : Clean cache
- [`check_repos()`](https://repo.data.llrs.dev/reference/check_repos.md)
  : Checks repositories
