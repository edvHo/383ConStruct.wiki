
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
    * StanHeaders
    * BH
    * RcppEigen
    * RcppParallel

2. Download Poplars and Black Bears datasets used in previous study  
* Dataset can be accessed here: https://datadryad.org/dataset/doi:10.5061/dryad.5qj7h09 
* Inputs  
  * Bear dataset (genotype data, coordinates, processed `.Robj`)  
  * Poplar dataset (genotype data, metadata, processed `.Robj`)  
* Outputs  
  * Organized dataset directories  
  * Ready-to-use input files for conStruct  

3. Run conStruct on sample datasets  
* Inputs  
  * SNP genotype or allele frequency data  
  * Geographic coordinates  
  * Model parameters (K, iterations)  
* Outputs  
  * `.conStruct.results.Robj` files  
  * Model outputs and admixture estimates  

4. Validate results  
* Inputs  
  * Sample dataset results  
  * Cross-validation scripts and outputs  
* Outputs  
  * Cross-validation statistics  
  * Confirmation of correct pipeline behavior  

5. Retrieve new dataset from Dr. Grillo and pre-process/format the data
* Inputs
  * Raw genomic dataset  
  * Geographic coordinates  
* Outputs
  * Formatted dataset (`.Robj`)  
  * Allele frequency matrix  
  * Coordinate file  

6. Run conStruct on new dataset (create figures and compare models)
* Inputs  
  * Formatted dataset  
  * Model parameters (K, iterations)  
* Outputs  
  * Final model results  
  * Cross-validation results  
  * Visualization-ready outputs  

7. Create documentation  
* Inputs  
  * Pipeline steps and commands  
  * Notes from testing and troubleshooting  
* Outputs  
  * Step-by-step installation guide  
  * Usage instructions  
  * Reproducible workflow documentation  

# Workflow
![5F4BAA62-5896-4282-9871-28726AFAB909_1_201_a](https://github.com/user-attachments/assets/f9a5505c-e853-4545-b7bb-474072aa93e9)

# Milestones
| Week | Ethan | Matt | Shawn |
|------|----------|----------|----------|
| Week 10 (Design Doc Due) | Milestones + Github Wiki Creation + Proposed Solution| Milestones + Presentation Slides | Milestones + Flowchart + Proposed Solution |
| Week 11 (Repo Check #1) | Install + Setup required materials | Install + Setup required materials | Install + Setup required materials |
| Week 12 (Progress Presentation) | Presentation | Presentation | Presentation |
| Week 13 (Repo Check #2) | Preprocess + Format data | Run data in R | Preprocess + Format data |
| Week 14 (Rough Draft Due) | Create Figures | Compare Models | Compare Models |
| Week 15 (Repo Check #3, Final Presentation) | Final presentation | Final presentation | Final presentation |
| Finals Week (Final Code, Final Application) | Finish Documentation | Finish Documentation | Finish Documentation |