# Chiaretti et al. (2004) - Acute Lymphoblastic Leukemia (ALL)

## Description

The data consist of the gene expression profiles measured from Affymetrix human 95Av2 arrays for 128 individuals with ALL. The [ALL package on Bioconductor](http://www.bioconductor.org/packages/release/data/experiment/html/ALL.html) contains the entire data set with a variety of covariates for each individual. We are primarily interested in the gene expression profiles and the assigned molecular biology of the cancer (mainly for those with B-cell ALL), BCR\/ABL, ALL\/AF4, and E2APBX etc. for machine learning studies including classification and clustering.

The ALL data have been studied in numerous journal articles and online resources.

## Data Source

We have collected the ALL data from the [ALL package on Bioconductor](http://www.bioconductor.org/packages/release/data/experiment/html/ALL.html).

## Reference

Sabina Chiaretti, Xiaochun Li, Robert Gentleman, Antonella Vitale, Marco Vignetti, Franco Mandelli, Jerome Ritz, and Robin Foa 'Gene expression profile of adult T-cell acute lymphocytic leukemia identifies distinct subsets of patients with different response to therapy and survival. _Blood_, 1 April 2004, Vol. 103, No. 7.

[Link to Original Paper](http://bloodjournal.hematologylibrary.org/content/103/7/2771.full.html)

## Preprocessing Performed

The robust multichip average (RMA) normalization method has been applied to all 12,625 gene expression levels.

## Statistical Analyses using this Data Set

**TODO**