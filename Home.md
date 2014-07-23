# Introduction

![](https://raw.githubusercontent.com/idekerlab/KEGGscape/develop/wiki/images/intro-example.png)

## What is KEGGscape?
KEGGscape is a [Cytoscape](http://www.cytoscape.org/) App for version 3.x series.  It supports KEGG pathway files in [KGML](http://www.kegg.jp/kegg/xml/) format, and reproduces KEGG pathway diagrams as standard network object in Cytoscape.  Users can integrate their own data sets with biologists-friendly KEGG Pathway diagrams easily.

### Differences between KEGGscape and other KEGG pathway viewers
Cytoscape has [large collection of apps](http://apps.cytoscape.org/), and you can integrate Cytoscape app of your choice and KEGG pathway visualizations along with powerful Cytoscape core features.  A good example for this combination is KEGGscape and [Enhanced Graphics](http://www.cgl.ucsf.edu/cytoscape/utilities3/enhancedcg.shtml) (see picture above).

**KEGGscape policy is ...**

![](https://f1000researchdata.s3.amazonaws.com/manuscripts/4838/3151f06f-ccf4-46bd-baf4-f58bd5f3353d_figure2.gif)

In this point KEGGscape differs from following two KEGG related Cytoscape apps in a fundamental way.

## What is the difference between KEGGscape and CyKEGGparser?
CyKEGGparser currently does not support Global and overview maps, however CyKEGGparser has several additional features, if you have interest in these features please refer http://f1000research.com/articles/3-145/v1

![](https://f1000researchdata.s3.amazonaws.com/manuscripts/4838/3151f06f-ccf4-46bd-baf4-f58bd5f3353d_figure1.gif)

## What is the difference between KEGGscape and CytoKegg?
CytoKegg currently does not support signal trunsduction pathways, however CytoKegg has also several additional features, if you have interest in these features please refer http://www.mdpi.com/2073-4409/3/2/563/htm 

## Is there any limitations?
Currently we don't support background image(like membrane or cellular compartment).
We will talk KEGG people about this usage of background image information.

![](https://f1000researchdata.s3.amazonaws.com/manuscripts/4838/3151f06f-ccf4-46bd-baf4-f58bd5f3353d_figure3.gif)

## Are there any examples for visualization with omics-data?
Transcriptome and Metabolome visualization examples are available.
To duplicate the processes, please refer...

## To recap
KEGGscape
- limits the function to reproduce KEGG pathway visual, and supports as many pathways as possible.
- is designed to produce the effect in combination with other app or pipeline
