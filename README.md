# AlgPred: Prediction of Allergenic Proteins and Mapping of IgE Epitopes

Welcome to the official repository for AlgPred, a web server that integrates multiple computational approaches to predict allergenic proteins and map IgE epitopes. This resource is designed to support researchers in food safety, allergy biology, and bioinformatics.

Web Server: https://webs.iiitd.edu.in/raghava/algpred/

ZENODO : https://doi.org/10.5281/zenodo.20108495

## Citation

Saha, S., & Raghava, G. P. S. (2006).
AlgPred: prediction of allergenic proteins and mapping of IgE epitopes.
Nucleic Acids Research, 34 (Web Server issue), W202–W209.
https://doi.org/10.1093/nar/gkl343


## About the Tool

AlgPred is a web-based prediction server developed to assess the allergenic potential of proteins using amino acid sequences as input. It consolidates multiple state-of-the-art prediction strategies into a single, accessible platform — addressing the FAO/WHO 2003 recommendation to use a weight-of-evidence approach rather than any single test.

The tool integrates methods based on:

* Support Vector Machine (SVM) using amino acid and dipeptide composition
* Motif-based prediction via MEME/MAST
* BLAST search against Allergen Representative Peptides (ARPs)
* IgE epitope similarity search
* Hybrid combinations of the above


## Key Features

### Dataset

* 578 allergens and 700 non-allergens for training/testing
* 323 allergens in the independent validation dataset
* 101,725 non-allergens from Swiss-Prot for false-positive evaluation
* 178 curated IgE epitopes (sourced from Bcipep and SDAP databases)
* 2,890 Allergen Representative Peptides (ARPs)

### Prediction Methods

* **SVM (Amino Acid Composition):** ~85% accuracy; high sensitivity with tunable threshold
* **SVM (Dipeptide Composition):** ~84% accuracy; encapsulates local amino acid order
* **IgE Epitope Mapping:** 17.47% sensitivity at 98.14% specificity (PID865 cut-off)
* **MEME/MAST Motif Search:** 93.94% sensitivity at relaxed E-value (100)
* **ARP BLAST Search:** 83.58% sensitivity at E-value 0.001 with only 15 false positives
* **Hybrid Approach (SVM + IgE):** Improved sensitivity (~44.5%) with maintained specificity (~98%)

### Validation Performance (Independent Dataset — 323 allergens)

| Method            | Sensitivity |
|-------------------|-------------|
| SVM (composition) | 84.21%      |
| SVM (dipeptide)   | 84.83%      |
| BLAST (ARP)       | 66.56%      |
| IgE epitope       | 10.84%      |
| MAST (ev100)      | 17.95%      |


## Overview

AlgPred provides a unified interface for:

* Allergenicity prediction from protein sequences
* IgE epitope mapping on allergenic proteins
* Tunable threshold selection (PPV/NPV-guided)
* Multi-approach consensus prediction
* Comprehensive output including score, distance from threshold, PPV, NPV


## Methods Summary

### SVM-Based Prediction

The Support Vector Machine was implemented using SVM_light with an RBF kernel. Two feature representations were used:

* **Amino acid composition** — fraction of each of 20 natural amino acids (20-dimensional vector)
* **Dipeptide composition** — fraction of all possible dipeptides (400-dimensional vector)

Performance was optimized by tuning SVM parameters to maximize accuracy while balancing sensitivity and specificity.

### IgE Epitope Scanning

178 curated IgE epitopes (≥5 amino acids) were scanned against query proteins using variable percent-identity (PID) cut-offs based on epitope length:

* Epitopes <10 aa → PID ≥ 80%
* Epitopes 10–15 aa → PID ≥ 60%
* Epitopes >15 aa → PID ≥ 50%

This strategy (PID865) yielded 17.47% sensitivity with 98.14% specificity.

### MEME/MAST Motif Search

Allergen motifs were derived using MEME (Multiple EM for Motif Elicitation) v3.0.4 and queried using MAST (Motif Alignment and Search Tool) via 5-fold cross-validation. High E-values improve sensitivity but reduce specificity.

### ARP BLAST Search

2,890 allergen-representative 24mer peptides (ARPs) from Bjorklund et al. (2005) were used as the reference database. BLAST searches at E-value ≤ 0.001 provided strong sensitivity (83.58%) with minimal false positives.


## Improvements Over Existing Methods

* First application of SVM to allergen prediction
* Novel IgE epitope-based scoring strategy with length-adjusted PID cut-offs
* Integration of multiple complementary approaches in a single server
* Enables consensus-based prediction (higher confidence when multiple methods agree)
* Publicly accessible web interface with flexible input/output options


## Limitations

* SVM-based methods show high false-positive rates on large Swiss-Prot datasets (~40–47%)
* IgE epitope method has low sensitivity due to limited known epitopes
* Motif-based approach has poor specificity at high E-values
* Small allergen sequences reduce dipeptide feature informativeness


## Applications

* Food allergenicity assessment (genetically modified foods, novel proteins)
* Biopharmaceutical safety screening
* Computational allergen research and benchmarking
* IgE epitope localization on protein sequences
* FAO/WHO guideline-compliant allergenicity evaluation


## Contact & Authors

Prof. G. P. S. Raghava
 IIIT DELHI
 
raghava@iiitd.ac.in
Bioinformatics Centre, Institute of Microbial Technology
Sector-39A, Chandigarh, India
raghava@imtech.res.in
http://www.imtech.res.in/raghava/algpred/


## License

This tool is distributed under the
Creative Commons Attribution Non-Commercial License (CC BY-NC 2.0 UK)
 
