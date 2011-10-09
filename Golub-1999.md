# Golub et al. (1999) - Leukemia

## Description

Bone marrow samples obtained from acute leukemia pa- tients at the time of diagnosis: 11 acute myeloid leukemia (AML) samples; 8 T-lineage acute lymphoblastic leukemia (ALL) samples; and 19 B-lineage ALL samples.

The data consist of the gene expression profiles measured from Affymetrix human 95Av2 arrays for 128 individuals with ALL. The [ALL package on Bioconductor](http://www.bioconductor.org/packages/release/data/experiment/html/ALL.html) contains the entire data set with a variety of covariates for each individual. We are primarily interested in the gene expression profiles and the assigned molecular biology of the cancer (mainly for those with B-cell ALL), BCR\/ABL, ALL\/AF4, and E2APBX etc. for machine learning studies including classification and clustering.

The Golub data set is often seen in two forms. In one case, the data are partitioned into a training and a test data set: we provide these as _golub_train_ and _golub_test_, respectively. In the other case, the training and the test data sets are combined into one data set: we have named this _golub_.

The Golub data set is possibly the most widely studied and cited microarray data set.

## Data Source and Preprocessing

We have collected the Golub data from the [golubEsets package on Bioconductor](http://www.bioconductor.org/packages/release/data/experiment/html/golubEsets.html). The robust multichip average (RMA) normalization method has been applied to all 12,625 gene expression levels.

## Reference

T. R. Golub, D. K. Slonim, P. Tamayo, C. Huard, M. Gaasenbeek, J. P. Mesirov, H. Coller, M. L. Loh, J. R. Downing, M. A. Caligiuri, C. D. Bloomfield, and E. S. Lander. 'Molecular Classification of Cancer: Class Discovery and Class Prediction by Gene Expression Monitoring', _Science_ 15 October 1999: 286 (5439), 531-537. [DOI:10.1126/science.286.5439.531]

[Link to Original Paper](http://www.sciencemag.org/content/286/5439/531.abstract)

[Project Website with Additional Materials](http://www.broadinstitute.org/cgi-bin/cancer/publications/pub_paper.cgi?mode=view&paper_id=43)

## Statistical Analyses using this Data Set

**TODO**