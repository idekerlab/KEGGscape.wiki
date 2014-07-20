# Outlines
1. How to preprocess the microarray data in ecoliLeucine package
2. How to import the microarray data into Cytoscape
3. How to merge tables in microarray data and corrensponding KEGG pathway

## How to preprocess the microarray data in ecoliLeucine package
Following R commands generates t-test results between two groups, mutants and controls, in a global expression profile. Here we filtered the T-test results (with threshold p.value < 0.05).

```R
source("http://bioconductor.org/biocLite.R")
biocLite(c("genefilter", "ecoliLeucine"))
library("ecoliLeucine")
library("genefilter")
data("ecoliLeucine")
eset = rma(ecoliLeucine)
r = rowttests(eset, eset$strain)
filtered = r[r$p.value < 0.05,]
write.csv(filtered, file="ttest.csv")
```
## How to import the microarray data into Cytoscape

* Import a pathway(eco00260), please refer https://github.com/idekerlab/KEGGscape/wiki/How-to-import-KGML-with-KEGGscape
  * Here we use KEGG API to download eco00260 kgml quickly
```
wget http://rest.kegg.jp/get/eco00260/kgml -O eco00260.xml
```
* Next import ttest.csv with Cytoscape (menubar **File --> Import --> Table --> File...** and open eco00260.xml)
* Import as unassigned table like this ![](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/import-ttest.png)

## How to merge tables in microarray data and corrensponding KEGG pathway
### Export KEGG pathway table
Open menubar **File --> Export --> Table...** and export **Node** table as keggnodes.csv

### Preprocess T-test matrix
Here we append a column for merging KEGG pathway and T-test matrix.
To append a column please run following Python script.
This Python script generates a table named **ttest4pathway.csv**.

```python
import csv
import re

ttest_re = re.compile("b[0-9]{4}")
lines = []

with open('ttest.csv') as ttest:
    ttestreader = csv.reader(ttest)
    for ttestrow in ttestreader:
        ttest_match = ttest_re.findall(ttestrow[0])
        if len(ttest_match) > 0:
            bnumber = ttest_match[0]
            bnumber_re = re.compile(bnumber)
            with open('keggnode.csv') as kegg:
                keggreader = csv.reader(kegg)
                for keggrow in keggreader:
                    kegg_match = bnumber_re.findall(keggrow[1])
                    if len(kegg_match) > 0:
                        lines.append(','.join(ttestrow) + ',' + keggrow[1] + '\n')

ttest4pathway = open('ttest4pathway.csv', 'w')

ttestheader = open('ttest.csv').readline().strip()
keggheader = open('keggnode.csv').readline().split(',')[1]

ttest4pathway.write(ttestheader + ',' + keggheader + '\n')
ttest4pathway.writelines(set(lines))
ttest4pathway.close()
```

### Importing T-test matrix for KEGG pathway
Open menubar ()


