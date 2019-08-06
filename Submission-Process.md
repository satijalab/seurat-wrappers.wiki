# How to submit a new wrapper

1. Fork the SeuratWrappers GitHub repository

1. Create a new file in the [`R/` directory](https://github.com/satijalab/seurat.wrappers/tree/master/R) with a name that corresponds to the method/package being submitted (eg. `fast_mnn.R`)

1. Add the wrapper code to the new R file. See [here](https://github.com/satijalab/seurat-wrappers/wiki/Code-Guidelines) for code guidelines

1. Create a vignette showcasing your method on a Seurat object using Rmarkdown. The RMD file should be placed in the [`docs/` directory](https://github.com/satijalab/seurat.wrappers/tree/master/docs). See [here](https://github.com/satijalab/seurat-wrappers/wiki/Vignette-Guidelines) for vignette guidelines

1. Submit a [pull request](https://github.com/satijalab/seurat-wrappers/pulls) to the SeuratWrappers GitHub repository. This will automatically trigger a [continuous integration build](https://github.com/satijalab/seurat-wrappers/wiki/Continuous-Integration) to ensure the vignette builds successfully
