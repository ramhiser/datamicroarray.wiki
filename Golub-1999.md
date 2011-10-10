# Golub et al. (1999) - Leukemia

## Description

The Golub et al. (1999) data consist of 47 patients with acute lymphoblastic leukemia (ALL) and 25 patients with acute myeloid leukemia (AML). Each of the 72 patients had bone marrow samples obtained at the time of diagnosis. Furthermore, the observations have been assayed with Affymetrix Hgu6800 chips, resulting in 7129 gene expressions (Affymetrix probes).

As discussed in the Bioconductor manual, "ALL arises from two different types of lymphocytes (T-cell and B-cell)", so we may wish to consider the data in terms of three classes: AML, ALL-T, and ALL-B. We provide the option to consider the data as two or three classes. Also, the Golub data set is often seen in two forms. In one case, the data are partitioned into a training and a test data set: we provide these as _golub_train_ and _golub_test_, respectively. In the other case, the training and the test data sets are combined into one data set: we have named this _golub_.

The Golub data set is possibly the most widely studied and cited microarray data set.

## Data Source and Preprocessing

We have collected the training, test, and combined versions of the Golub data from the [golubEsets package on Bioconductor](http://www.bioconductor.org/packages/release/data/experiment/html/golubEsets.html). According to the Bioconductor reference manual, the data have been "transformed slightly."

## Reference

T. R. Golub, D. K. Slonim, P. Tamayo, C. Huard, M. Gaasenbeek, J. P. Mesirov, H. Coller, M. L. Loh, J. R. Downing, M. A. Caligiuri, C. D. Bloomfield, and E. S. Lander. 'Molecular Classification of Cancer: Class Discovery and Class Prediction by Gene Expression Monitoring', _Science_ 15 October 1999: 286 (5439), 531-537. [DOI:10.1126/science.286.5439.531]

[Link to Original Paper](http://www.sciencemag.org/content/286/5439/531.abstract)

[Project Website with Additional Materials](http://www.broadinstitute.org/cgi-bin/cancer/publications/pub_paper.cgi?mode=view&paper_id=43)

## Statistical Analyses using this Data Set

**TODO**