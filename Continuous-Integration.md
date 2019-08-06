# Automated Testing and Continuous Integration

SeuratWrappers uses [Microsoft's Azure Pipelines](https://dev.azure.com/seuratpackage/seurat-wrappers) to automatically build vignettes for new and modified methods. The process consists of finding the `.R` and `.Rmd` files that have been modified, determining the [corresponding `.Rmd`](https://github.com/satijalab/seurat-wrappers/wiki/Vignette-Guidelines#vignette-structure-and-placement) file for modified `.R` files, and building only the changed vignettes. All output formats will be built during this process.

## Build Environment

The build environment is set up as follows:

| Operating System | Ubuntu 16.04 Xenial Xerus |
| R Version | 3.5 |
| Seurat Version | 3.0.2 |

Other packages installed include:
 - [rmarkdown](https://cran.r-project.org/package=rmarkdown)
 - [devtools](https://cran.r-project.org/package=devtools)
 - [BiocManager](https://cran.r-project.org/package=BiocManager)
 - [pcaMethods](https://doi.org/doi:10.18129/B9.bioc.pcaMethods)
 - [scran](https://doi.org/doi:10.18129/B9.bioc.scran)
 - [Dependencies](https://github.com/satijalab/seurat-wrappers/blob/master/DESCRIPTION), including suggested packages, for SeuratWrappers

## Deployment

Currently, SeuratWrappers does **not** implement continuous deployment. This means that vignettes built under Azure Pipelines will not be pushed back to the repository. Please ensure that all vignettes are built properly when submitting a pull request to SeuratWrappers
