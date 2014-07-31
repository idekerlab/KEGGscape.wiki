## Introduction
This is a step-by-step instruction how to visualize time-series metabolome profiles with Cytoscape.  This workflow was used for the following paper:

[Espinoza, Carmen, et al. "Interaction with diurnal and circadian regulation results in dynamic metabolic and transcriptional changes during cold acclimation in Arabidopsis." PloS one 5.11 (2010): e14101.](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0014101)

## Workflow 

### Importing Arabidopsis thaliana TCA Cycle Pathway from KEGG
* Import pathway __ath00020__.  Please read [KEGGScape documents](https://github.com/idekerlab/KEGGscape/wiki/How-to-import-KGML-with-KEGGscape) for more details.
* We recommend to use KEGG API to download KGML files:
```
wget http://rest.kegg.jp/get/ath00020/kgml -O ath00020.xml
```

### Importing Time-Series Metabolome Profile
* Download the data table from [here](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/data/light-dark-20.csv).
  * This data is from Espinoza's paper.
  * We added KEGG compound ID to Espinoza's data with [MetMask](http://metmask.sourceforge.net/).
  * For more information, please refer to [Redestig, Henning, et al. "Consolidating metabolite identifiers to enable contextual and multi-platform metabolomics data analysis." BMC bioinformatics 11.1 (2010): 214.](http://www.biomedcentral.com/1471-2105/11/214)
* Import this table by clicking **Import Table From File** menu and open **light-dark-20.csv** like

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/import-metabolome.png)

## Merging KEGG pathway table and metabolome profile table
- Click menubar(**Tools --> Merge --> Tables...**) and set like ![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/merge-metabolome.png)

## Vizmap time-series profile with Enhanced Graphics app
- We use [Enhanced Graphics app](http://www.cgl.ucsf.edu/cytoscape/utilities3/enhancedcg.shtml) to Vizmap metabolome time-series barchart to KEGG compound.
 - Please install Enhanced Graphics app from menubar **Apps --> App Manager**
- Click **Create New Column** icon in **Table Panel** to append a column for Enhanced Graphics app like ![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/create-column4enhancedgraphics.png)
 - Here we named the column as **chart**.
 - Fill the metabolome profile mapped cell **barchart: attributelist="ld20t14,ld20t16,ld20t20,ld20t24,ld20t28,ld20t32,ld20t36,ld20t40,ld20t44,ld20t48,ld20t52,ld20t56,ld20t60,ld20t64,ld20t68,ld20t72" colorlist="up:red,down:blue" showlabels="false"** like ![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/cell4enhancedgraphics.png)
- Click **Style** in **Control Panel**, and click **Show All** from **Properties** pull down menu
 - Un-check the **Fit Custom Graphics to node** option
 - Set properties like ![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/vizmap-enhancedgraphics.png)

finally you can get ![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/metabolome-visualization.png)