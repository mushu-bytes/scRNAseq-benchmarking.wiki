# Section Overview

This workflow is meant to host the developmental code for testing different combinations of normalization and integration methods. The code hosted in this repository is packaged into a snakemake pipeline at https://github.com/mushu-bytes/scelect.

This section will first give an overview of the filestructure of the repo, and then will describe each section in-depth.

# Overview of Filestructure

In the directory Rscripts, scelect_seurat.R is an rscript for reading in data from disk and applying sctransform with both CCA and RPCA. The silhouette scores are calculated and later plotted. The method with the best silhouette score (CCA or RPCA) is then wrote to disk.

In the directory scprocessing, we have developed a python package that executes a grid search on combinations of normalization and integration methods. Each stage of a single-cell preprocessing workflow (Quality Control, Normalization, Integration) inherits from the class PipelineStep, which are then encapsulated into the class Pipeline. By adding particular "steps" into the pipeline workflow, the pipeline object can execute each preprocessing step, stored in (scprocessing/QC.py, scprocessing/Normalization.py, scprocessing/Integration.py). The class SelectPipeline is responsible for taking in lists of Quality Control, Normalization, and Integration methods, as functions or function names available in scanpy as strings, and iterating over every single combination. After integration, the integrated data is clustered and the quality of clusters is used to evaluate the integration method. Metrics are available in scprocessing/metrics.py.

# Normalization

Given a list of anndata objects, this class (scprocessing/Normalization.py) will normalize each dataset individually. The constructor for the class requires a method, which can either be a string or a function. The string must be a name for a function in the scanpy library that is able to normalize single cell data. So far, the following normalization methods are available:

1. zheng17
2. seurat
3. weinreb17

If the user would like to 




