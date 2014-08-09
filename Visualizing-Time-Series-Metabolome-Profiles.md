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
* Import this table by clicking **Import Table From File** menu and open **light-dark-20.csv**:


![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/import-metabolome.png)

### Merging KEGG Pathway and Metabolome Profile
* Click menu bar (**Tools --> Merge --> Tables...**) and select the following options:

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/merge-metabolome.png)

### Create Visual Style with EnhancedGraphics App
* [EnhancedGraphics app](http://www.cgl.ucsf.edu/cytoscape/utilities3/enhancedcg.shtml) is required to create custom Visual Style for metabolome time-series barchart.
* Install EnhancedGraphics app from menu bar: **Apps --> App Manager**
* Click **Create New Column** icon in **Table Panel** to create a new column for EnhancedGraphics app:

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/create-column4enhancedgraphics.png)

* Set column name to **chart**
* Fill the cells with chart generation instruction:

````
barchart: attributelist="ld20t14,ld20t16,ld20t20,ld20t24,ld20t28,ld20t32,ld20t36,ld20t40,ld20t44,ld20t48,ld20t52,ld20t56,ld20t60,ld20t64,ld20t68,ld20t72" colorlist="up:gray,zero:gray,down:gray" showlabels="false" range="-0.3,0.3"
````

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/cell4enhancedgraphics.png)

* Click **Style** tab in **Control Panel**, and select **Show All** from **Properties** pull down menu
  * Uncheck the **Fit Custom Graphics to node** option
  * Set properties for Custom Graphics:

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/vizmap-enhancedgraphics.png)

* Finally, you will get the view like the following:

![this image](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/metabolome-visualization.png)

## Duplicating the process with IPython Notebook

However the view is a little bit different, you can duplicate the process with IPython Notebook.
Please refer [introduction notebook](http://nbviewer.ipython.org/github/idekerlab/cy-rest-python/blob/develop/index.ipynb) and [this notebook for duplicating the process](http://nbviewer.ipython.org/github/idekerlab/cy-rest-python/blob/develop/advanced/CytoscapeREST_KEGG_time_series.ipynb).