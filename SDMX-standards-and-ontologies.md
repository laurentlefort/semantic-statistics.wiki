### SDMX activities

SDMX expert group meeting late 2018 https://sdmx.org/wp-content/uploads/2018_Experts_Workshop_summary_final.pdf

Learning Analytics Community Exchange Specifications and Standards - Quick Reference Guide
http://www.laceproject.eu/wp-content/uploads/2016/01/3-Specifications-and-Standards-Quick-Reference-Guide.pdf

Methods to Foster Transparency and Reproducibility of Federal Statistics: Proceedings of a Workshop https://www.nap.edu/catalog/25305/methods-to-foster-transparency-and-reproducibility-of-federal-statistics-proceedings
(presentation of SDMX activities chapter 8 ) https://www.ncbi.nlm.nih.gov/books/NBK539677/pdf/Bookshelf_NBK539677.pdf

### Influence on RDF Data Cube (also in QB page)

2009 SDMX User guide https://sdmx.org/wp-content/uploads/sdmx-userguide-version2009-1-71.pdf _Document introducing the concepts of data cube, dimensions/measures, DSD ..._

2013 SDMX guidelines for DSDs https://sdmx.org/wp-content/uploads/SDMX_Guidelines_for_DSDs_1.0.pdf

Simon Field (2010) SDMX and the semantic web: implications for publishers of statistical data http://www.unece.org/fileadmin/DAM/stats/documents/ece/ces/ge.50/2010/wp.27.e.pdf _a snapshot of the ideas behind RDF Data Cube at the very beginning of its development  (only useful if interested in the linkage to what's in SDMX)_

### Linked SDMX 

Csarven Capadisli work on serving RDF content derived from SDMX data originally hosted on .Stat servers see [RDF Data Cube](https://github.com/laurentlefort/semantic-statistics/wiki/RDF-Data-Cube) page for the RDF-related information

Example of documentation about the .Stat (SDMX) web services used by Csarven Capadisli to access data 
* http://stat.data.abs.gov.au/sdmxws/sdmx.asmx

More recent documents from ".Stat community" (if you want to catchup with current status of .Stat stack)
* .Stat suite (new Beta open source - June2019) https://siscc.org/ [@sisccommunity](https://twitter.com/sisccommunity) [dotstatsuite-documentation](https://sis-cc.gitlab.io/dotstatsuite-documentation/)
* [Eurostat SDMX-RI web services](https://ec.europa.eu/eurostat/web/sdmx-infospace/sdmx-it-tools/sdmx-ri-web-service) ; [sdmx-it-tools](https://ec.europa.eu/eurostat/web/sdmx-infospace/sdmx-it-tools)
* SDMX Technical Standards Working Group https://github.com/sdmx-twg 
* OECD Digital Practices and Solutions https://github.com/cis-itn-oecd
* SDMX-JSON https://github.com/TerriaJS/terriajs/issues/1514 (TerriaJS = National Geospatial Data catalogue/map project)

# SDMX Metadata ontology

Franck Cotton SDMX Metadata An RDF vocabulary for representing the SDMX metadata model Draft Community Group Report 09 April 2017 https://linked-statistics.github.io/SDMX-Metadata/sdmx-metadata.html
_An attempt to express the  to express the “metadata” part of the SDMX information model (Metadata Structure Definition and Metadata Set) ([SDMX-MM]) using RDF and related standards. We will take example on the work done for the Data Cube ([vocab-data-cube]), which is an RDF vocabulary expressing the “data” part of the SDMX model._ 


### VTL 

A Validation and Transformation Language for SDMX cubes
See [Derived-variables-and-cube-transformations-VTL-QB-equations](https://github.com/laurentlefort/semantic-statistics/wiki/Derived-variables-and-cube-transformations-VTL-QB-equations)