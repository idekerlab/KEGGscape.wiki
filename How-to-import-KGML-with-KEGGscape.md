# How to import KGML with KEGGscape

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
Once you install this plugin, you can load KGML files just like other network files.  Please select **File --> Import --> Network --> File...(or click Import Network From File toolbar icon)** and specify the KGML file in your disk.

### Limitations
KEGGscape does not support background hand-drawn diagrams(like compartment).
