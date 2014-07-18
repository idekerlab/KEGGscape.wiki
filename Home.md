# KEGGscape User Manual

## Install
KEGGscape app is available from Cytoscape App Manager.
To install KEGGscape, you just need to open the manager (**Apps --> App Manager**) and select KEGGscape from the middle box.

![](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/appmanager.png)

## Load KEGG Pathway Files
### Where are the KGML Pathway files?
KGML files are available from KEGG web site:

* [KEGG Pathway Database](http://www.kegg.jp/kegg/pathway.html)

To download a KGML file, you need to click the pathway name, and then select a species name.  KEGG web application creates a link to KGML file on the top:

![download kgml](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/src/main/resources/docs/images/link_to_kgml.png)

### Load KGML File
Once you install this plugin, you can load KGML files just like other network files.  Please select **File --> Import --> Network --> File...** and specify the KGML file in your disk.

### Supported Pathway Files
Currently, KGMLReader supports metabolic pathways only since KGML files does not include hand-drawn diagrams in other categories.

## Get More Information about Compounds/Reactions
You can right-click on compound/enzyme node to create link to full description of them.  Cytoscape automatically opens a web browser and display the page.

![link to compound](https://github.com/cytoscape/kgmlreader/raw/master/docs/images/link_to_compound.png)

## Expand Maplink (Link to Other Pathway) Nodes
Some of the nodes in KEGG pathways are Maplink, which are the links to other pathways.  You can load those pathways by right-click the node and select the following menu item:

![link to pathway](https://github.com/cytoscape/kgmlreader/raw/master/docs/images/link_to_pathway.png)

Then, Cytoscape automatically load the pathway data from KEGG web site and creates link to the new pathway from the node:

![Nested link to pathway](https://github.com/cytoscape/kgmlreader/raw/master/docs/images/nested_pathway.png)

You can switch the view to the linked pathway by selecting _**Nested Network-->Go to Nested Network**_ in the right-click menu.