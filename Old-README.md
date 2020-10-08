#### Full support for KEGG Pathway Database

![](http://cl.ly/XbiV/kegg_human2.png)

![](http://cl.ly/Xbha/kegg_cell_cycle.png)


Now KEGGScape supports all pathway data available in KGML format, including:

* Metabolic Pathways
* Global Map for Metabolic Pathways
* Overview Maps
* Signaling Pathways
* Organismal Systems
* Human Disease Pathways


#### Better Visual Styles
We have tweaked custom _Visual Style_ to present as mush information as possible out of the original KGML files.  Directionality and type of reactions/relations are mapped to human understandable visual properties.

![](http://cl.ly/XbmY/kegg_human_cancer.png)


#### Maplink Expansion from Context Menu
KEGG pathways have _maplink_ nodes which point to other pathways.  Cytoscape can automatically import those pathways by selecting a context menu:

![](http://cl.ly/Xbri/kegg_expand.png) 

- Select a maplink node and right-click to expand!

![](http://cl.ly/XbAd/kegg_mapk.png)

- Actual pathway data will be fetched dynamically from KEGG pathway database.

#### View Details in Web Browser
If you need complete information about compounds, genes, or pathways, you can view details in web browser by selecting right-click menu item.

![](http://cl.ly/XbwG/details1.png)

![](http://cl.ly/Xast/details2.png)


#### Network Colleciton Support
From this version, KEGGScape supports network collection.  You can organize your pathways based on the biological context.

![](http://cl.ly/Xbca/kegg_organized.png)


#### Import Extra Annotations from KEGG
By checking options in import window, you can add extra information from KEGG:

* KEGG Modules
* Diseases
* Pathway classes

#### Group Support
Group information in KGML is now mapped to Cytoscape's CyGroup.  This means intrnally, grouped nodes are handled as CyGroup, instead of set of nodes.

- Default representation (set of individdual nodes):

![](http://cl.ly/XbO6/group1.png)

- Collapsed to a single group node:

![](http://cl.ly/Xbt6/group2.png)

#### Bug Fixes
Lots of bugs are fixed.  Some of the missed edges in the last version are now correctly mapped in the view.

----
## Future Plan
#### TODO
* Advanced example workflow written with [cy-rest](https://github.com/keiono/cy-rest/wiki) and IPython Notebook
* Automatic import from list of pathway IDs
* Import additional annotation on-demand:
	* KEGG Modules
	* Drug targets
	* etc.
* Expanding pathways in existing network view

