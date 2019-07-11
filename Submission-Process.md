# How to submit a new wrapper

1. Fork the SeuratWrappers GitHub repository
2. Create a new file in the `R/` directory with a name that corresponds to the method/package being submitted (eg. `fast_mnn.R`)
3. Add the wrapper code to the new R file
4. Create a vignette showcasing your method on a Seurat object using Rmarkdown. The RMD file should be placed in the `docs/` directory. See [here]() for vignette guidelines
5. Bump the version number of SeuratWrappers; new wrappers should correspond to a new minor version (eg. 1.0.3 &rarr; 1.1.0), patches should correspond a new point version (eg. 1.1.9 &rarr; 1.1.10)
6. Submit a pull request to the SeuratWrappers GitHub repository