# Section Overview

This workflow is meant to host the developmental code for testing different combinations of normalization and integration methods. The code hosted in this repository is packaged into a snakemake pipeline at https://github.com/mushu-bytes/scelect.

This section will first give an overview of the filestructure of the repo, and then will describe each stage of the pipeline in-depth. In each section regarding a particular stage of the pipeline, both an overview of the functionality and shortcomings of the stage will be given.  

# Overview of File Structure

## R scripts
In the directory Rscripts, scelect_seurat.R is an rscript for reading in data from disk and applying sctransform with both CCA and RPCA. The silhouette scores are calculated and later plotted. The method with the best silhouette score (CCA or RPCA) is then wrote to disk.

Originally, we wanted to somehow encapsulate the R scripts within python in order to run both Seurat methods and methods native to Scanpy in a singular python environment. However, building python wrappers around Seurat/R proved to be unreliable. In particular, it was difficult to predict how an anndata object loaded into memory would be converted into a Seurat object. This github issue from Theis lab also corroborates on our observations regarding the difficulty of in-memory interoperatibility between R and python while converting between anndata and Seurat objects: https://github.com/theislab/single-cell-tutorial/issues/98. As a result, we chose to to run our python and R code separately via Snakemake, which is further described in the snakemake repository https://github.com/mushu-bytes/scelect.

Due to pivoting from writing python wrappers for Seurat to Snakemake, the R scripts are not well organized and is mainly spaghetti code. My apologies in advance.

## Python package
In the directory scprocessing, we have developed a python package that executes a grid search on combinations of normalization and integration methods. Each stage of a single-cell preprocessing workflow (Quality Control, Normalization, Integration) inherits from the class PipelineStep, which are then encapsulated into the class Pipeline. By adding particular "steps" into the pipeline workflow, the pipeline object can execute each preprocessing step, stored in (scprocessing/QC.py, scprocessing/Normalization.py, scprocessing/Integration.py). The class SelectPipeline is responsible for taking in lists of Quality Control, Normalization, and Integration methods, as functions or function names available in scanpy as strings, and iterating over every single combination. After integration, the integrated data is clustered and the quality of clusters is used to evaluate the integration method. Metrics are available in scprocessing/metrics.py.

# Quality Control

## Implementation

In scprocessing/QC.py, there is a brief skeleton of a Quality Control function that runs quality control metrics and performs doublet filtering. Given a list of anndata objects, the QC class would perform quality control on each dataset individually and return a list of anndata objects. 

## Shortcomings

Originally, our team thought that we could implement a QC step similarly to a Normalization and Integration Step. However, performing Quality Control is incredibly case dependent, moreso than choosing a normalization and integration method, so we believed that tailoring a general QC function might be infeasible, so we left it under development. 

# Normalization

## Implementation

Given a list of anndata objects, this class (scprocessing/Normalization.py) will normalize each dataset individually, and return a list of normalized anndata objects. The constructor for the class requires a method, which can either be a string or a function. The string must be a name for a function in the scanpy library that is able to normalize single cell data. So far, the following normalization methods are available:

1. zheng17 (https://scanpy.readthedocs.io/en/stable/api/generated/scanpy.pp.recipe_zheng17.html)
2. seurat (an older version of normalization, not sctransform) (https://scanpy.readthedocs.io/en/stable/api/generated/scanpy.pp.recipe_seurat.html)
3. weinreb17 (https://scanpy.readthedocs.io/en/stable/api/generated/scanpy.pp.recipe_weinreb17.html)

If the user would like to pass in their own normalization method, the method must adhere to scanpy structure, since the class assumes that the function will be able to be called / run as a scanpy normalization method.

## Shortcomings

Unfortunately, this class does not have many normalization methods available. In order to address this, we included the option of providing a user defined function, however not much guidance / framework is given to do that. However, as long as it adheres to scanpy style, it should still remain functional, as our pipeline is currently build upon the scanpy libraries. 

# Integration

## Implementation

Similarly to the Normalization class, the Integration class is also designed to accept custom integration methods that fit the mold of a scanpy function. In addition, upon initialization, the Integration class is also designed to accept a key (to integrate on) and a resolition (hyperparameter for clustering).

Given a list of anndata objects, the following steps are executed:
1. The list of anndata objects are concatenated into a single anndata object.
2. PCA is run on the concatenated anndata object.
3. The concatenated anndata object is integrated based on the key that was passed into the method.
4. A nearest neighbor distance matrix is calculated based on the concatenated anndata object.
5. UMAP is applied. 
6. Leiden Clustering is run.
7. UMAP plot is generated.

Shortcomings:

The largest shortcoming of the Integration class is the failure to separate the integration method from the clustering method, reducing the flexibility of the package and limiting the user's ability to better apply the workflow to their dataset. Similarly to the normalization class, not much structure / framework is given not tested in passing in a custom function. 

# Metrics

## Implementation

There are two different types of metrics implemented:

1. Metrics using cell type labels

Importing from the scib package (https://scib.readthedocs.io/en/latest/) introduced in the paper https://www.nature.com/articles/s41592-021-01336-8, we include normalized mutual information and the adjusted rand index. 

2. Metrics not using cell type labels

Without cell type labels, we defaulted to pure mathematical measurements, such as silhouette score, davies-bouldin score, and the calinski-harabasz score. In addition, we also tried to introduce a metric that finds the top genes per cluster and finds the average pairwise jaccard similarity. 

## Shortcoming

First, there are numerous methods available in the scib package that we have not included. Expanding the metrics and importing more from scib may allow more functionality. In addition, there is a bug where from SelectPipeline does not pass in a parameter to specify the field pertaining to the cell_type/ground truth field.

# Pipeline Selection

## Implementation

The Pipeline Selection process, encapsulated in scprocessing/SelectPipeline.py, is the main class in the package. As parameters, the function requires:

1. qc: a list of user selected qc steps (currently not developed).
2. normalization: a list of user selected normalization steps.
3. integration: a list of user selected integration steps.
4. metrics: a list of user selected metrics.
5. key: a string denoting the variable integrate on.
6. resolution_range: a list representing the range of resolution values to iterate across.
7. store_all_clusters: a boolean whether or not to store all the generated clusters in the SelectPipeline object.

When searching across specified quality control, normalization, and integration steps, the following parameters are needed:
1. data: a list of anndata objects.
2. key_metric: a string denoting the metric used to determine the ultimate clustering selected. 

The search method of Select Pipeline works as follows:

- QC is applied (if any)
- for norm_method in normalization:
    - normalization is applied
        - for integrate_method in integration:
            - for resolution in resolution_range:
                -integration is applied
            -Based on the key metric selected, the resolution is selected
            -Using the best resolution, integration is conducted and the resulting anndata object/clusters are evaluated.
- the best integrated anndata object, a report containing all of the selected metrics, and a pipeline object with the steps selected is returned. 

The report generated will consist of all of the selected metrics, runtime, and the number of clusters.

In addition, the most expressed genes of each cluster are also stored inside the SelectPipeline object. Moreover, if the store_all_clusters is set to true, all of the generated clusters (1 for each normalization and integration combo) will be returned.

## Shortcomings

In addition to cluster quality, cluster stability should also be experimented as a metric. Since it is very difficult to score the quality of a cluster, intermediate clustering metrics that measure cluster stability and robustness may be more reliable. In addition, some of the parameters are poorly named. For example, the clusters in the SelectPipeline object doesn't hold clusters but anndata objects.


# Visualizations

## Implementations

In scprocessing/visualization.py, basic visualizations of the results are generated. Each available metric is graphed on a bar chart and are included along with the UMAP plot of the clusters.

## Shortcomings

Basic plot generated by matplotlib, doesn't have any flexibility and only works if all the metrics can be applied.