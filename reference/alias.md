# Links

Retrieve links of repository packages to other packages' documentation.

## Usage

``` r
alias(packages = NULL)
```

## Arguments

- packages:

  A vector with packages or `NULL` for all packages.

## Value

A data.frame with three columns: Package, Source and Target. NA if not
able to collect the data from the repository.

## Note

For completeness it also provides the alias of R packages themselves.

## See also

Other alias:
[`base_alias()`](https://repo.data.llrs.dev/reference/base_alias.md),
[`cran_alias()`](https://repo.data.llrs.dev/reference/cran_alias.md)

## Examples

``` r
oldrepos <- getOption("repos")
setRepositories(ind = c(1, 2), addURLs = "https://cran.r-project.org")
# show repositories
getOption("repos")
#>                                          CRAN 
#>                  "https://CRAN.R-project.org" 
#>                                      BioCsoft 
#> "https://bioconductor.org/packages/3.24/bioc" 
#>                                               
#>                  "https://cran.r-project.org" 
# \donttest{
head(alias(c("ggplot2", "BiocCheck")))
#> Warning: Packages found in multiple repositories‘a11yShiny’
#>   Package   Source         Target
#> 1 ggplot2 Coord.Rd          Coord
#> 2 ggplot2 Coord.Rd CoordCartesian
#> 3 ggplot2 Coord.Rd     CoordFixed
#> 4 ggplot2 Coord.Rd      CoordFlip
#> 5 ggplot2 Coord.Rd       CoordMap
#> 6 ggplot2 Coord.Rd     CoordPolar
# }

# Clean  up
options(repos = oldrepos)
```
