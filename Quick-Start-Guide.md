## KGMLReader plugin is compatible with Cytoscape 2.8.3.

1. download kgmlreader-*.jar from [Cytoscape app store](http://apps.cytoscape.org/apps/kgmlreader)
2. copy kgmlreader-*.jar to _plugins_ folder under Cytoscape home directory.
3. run Cytoscape
4. import kgmlreader from menubar(File -> Import -> Network (Multiple File Types))
5. input KGML REST URL for example, **http://rest.kegg.jp/get/hsa00010/kgml**

KGMLReader automatically import KEGG fields not in KGML in background.
If you want to stop the background process, please check off **Automatic Annotation Import from TogoWS** from menubar **Plugins -> KEGG Browser -> Options**

![text](https://raw.github.com/cytoscape-apps/kgmlreader/master/images/turnOffTogoWS.png)