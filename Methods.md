# Overview of Filestructure

This workflow is meant to be reproducible application for testing different combinations of normalization and integration methods. In this repo, we have the developmental code used to benchmark methods. The code hosted in this repository is packaged in a snakemake pipeline at https://github.com/mushu-bytes/scelect.

In the directory Rscripts, scelect_seurat.R is an rscript for reading in data from disk and applying sctransform with both CCA and RPCA. The silhouette scores are calculated and later plotted. The method with the best silhouette score (CCA or RPCA) is then wrote to disk.

In the directory scprocessing, we have developed a python package that executes a grid search on combinations of normalization and integration methods. Each stage of a single-cell preprocessing workflow (QC, Normalization, Integration) inherits from the class PipelineStep, which are then encapsulated into the class Pipeline. By adding particular "steps" into the pipeline workflow, the pipeline object can execute each preprocessing step, stored in (scprocessing/QC.py, scprocessing/Normalization.py, scprocessing/Integration.py).



