# Outlines
1. How to preprocess the microarray data in ecoliLeucine package
2. How to import the microarray data into Cytoscape
3. How to merge tables in microarray data and corrensponding KEGG pathway

## How to preprocess the microarray data in ecoliLeucine package
```
source("http://bioconductor.org/biocLite.R")
biocLite(c("genefilter", "ecoliLeucine"))
library("ecoliLeucine")
library("genefilter")
data("ecoliLeucine")
eset = rma(ecoliLeucine)
r = rowttests(eset, eset$strain)
write.csv(r, file="ttest.csv")
```
## How to import the microarray data into Cytoscape
```
wget http://rest.kegg.jp/get/eco00260/kgml -O eco00260.xml
```


## How to merge tables in microarray data and corrensponding KEGG pathway

