
***
# Overview
A major challenge in population genetics is distinguishing between continuous genetic variation across geographic space and discrete population structure. Many commonly used clustering methods assume that populations exist as clearly defined groups, but this assumption often fails in natural systems where genetic similarity changes gradually with distance due to processes such as isolation by distance. As a result, these methods can incorrectly identify artificial clusters and overestimate population structure, leading to misleading biological interpretations.

The conStruct framework was developed to address this limitation by modeling genetic variation as a combination of continuous spatial processes and discrete population layers. Instead of forcing individuals into strict clusters, conStruct allows genetic relatedness to decay with geographic distance while still capturing meaningful population structure when it exists. This approach provides a more realistic representation of how populations are structured in nature and helps resolve the long-standing “clines vs. clusters” problem in population genetics.

The goal of this project is to develop a reproducible and user-friendly workflow for installing and running conStruct on genomic datasets. The workflow will first be validated using known example datasets (Black Bears and Poplars) and then applied to an additional provided dataset The final deliverable will be a clear, step-by-step guide that enables users to install conStruct, run analyses, and interpret results independently, ensuring that future researchers can reliably apply this method without extensive troubleshooting.


Reference:

Gideon S Bradburd, Graham M Coop, Peter L Ralph, Inferring Continuous and Discrete Population Genetic Structure Across Space, Genetics, Volume 210, Issue 1, 1 September 2018, Pages 33–52, https://doi.org/10.1534/genetics.118.301333

# Context
This project focuses on installing and validating conStruct for use in analyzing a new population genomic dataset. The software will first be tested using datasets from a previous study (Black Bears and Poplars) to ensure correct installation and functionality. Once validated, conStruct will be applied to the new dataset that will be provided. Clear documentation of the installation process and usage will be created to ensure the workflow is reproducible and can be reliably used by future users.

# Goals
* Successfully install and configure conStruct and all dependencies
* Run and validate conStruct on downloaded Black Bears and Poplars sample Data
* Apply workflow to new dataset provided
* Create a clear, reproducible tutorial of the use installation and use of conStruct for future users

### Non-Goals
* Do not need to create dataset. Datasets will be provided

# Proposed Solution
1. Install conStruct and dependencies in R
* Dependencies
  * Direct dependencies
    * Rcpp
    * methods
  * Imported Packages
    * rstan
    * rstantools
    * caroline
    * gtools
    * foreach
    * parallel
    * doParallel
  * Linked Libraries
    * StandHeaders
    * BH
    * RcppEigen
    * RcppParallel
2. Download Poplars and Black Bears datasets used in previous study
3. Run conStruct on sample datasets
4. Validate results
5. Prepare new dataset
6. Run conStruct on new dataset
7. Create documentation

# Milestones