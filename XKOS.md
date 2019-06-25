# XKOS

In a nutshell
* extension of SKOS developed for statistical classifications 
* routinely used by National Statistical Offices (NSOs) e.g. ISTAT, INSEE, also here at ABS but not as popular as it could be outside the SemStats community, possibly because _levels_ are not handled in RDF data cube vocabulary
* some open source tools created by UNECE working group for the creation and exploration of XKOS content (sub-activity of HLG-MOS collaborative work around ontologies and linked data)

The XKOS specification defines:
* how to associate concepts to levels in a classification (it is important to note here that classification may have missing intermediate level e.g. the child concept of a concept at level 2 may be a concept at level 4)
* alternative concept top concept relationships to the broader and narrower relationships defined in SKOS, capturing major variants of these relationships found in statsitical classifications
* how to define concepts to concepts mappings using _correspondence tables_ the way National Statistical Offices define them
* how to add explanatory notes

The European NSOs using XKOS were have also been using an XML-based format known as CLASET which is used in the backend of the RAMON server https://ec.europa.eu/eurostat/ramon/index.cfm?TargetUrl=DSP_PUB_WELC
The [documentation](https://ec.europa.eu/eurostat/ramon/miscellaneous/documentation/message_implementations_guides/xml_schema_documentation.doc) of the CLASET XML schema is available. 

The home page for XKOS is http://www.ddialliance.org/Specification/RDF/XKOS

The GitHub repository for XKOS is https://github.com/linked-statistics/xkos

### Additional XKOS references


Franck Cotton XKOS (presentation at SemStats 2013) http://semstats.org/2013/content/extending-skos-for-describing-statistical-classifications/slideshow.pdf

Franck Cotton XKOS and how to use it http://eddi-conferences.eu/ocs/index.php/eddi/eddi14/paper/viewFile/152/105

Franck Cotton XKOS (presented at UNECE meeting, paper) https://www.unece.org/fileadmin/DAM/stats/documents/ece/ces/ge.40/2013/WP10.pdf

XKOS best practice: https://github.com/FranckCo/Stamina/blob/master/doc/xkos-best-practice.md SPARQL queries for XKOS content validation
 
Examples of XKOS in action https://github.com/FranckCo/Stamina/tree/master/src/xsl (transformation)

ISTAT XKOS implementation
paper: http://dia.uniroma3.it/~maccioni/files/semstats2014.pdf
slides: http://semstats.org/2014/content/publishing-official-classifications-in-linked-open-data/slideshow.pdf

SemStats  2016 challenge: http://semstats.org/2016/challenge/classifications

HLG Modernising Stats (2016) Implementing Modern Stats Standards Linked Open Metadata Design Guidelines [slides](http://www1.unece.org/stat/platform/download/attachments/125436139/LinkedOpenMetadata2016HLGWorkshop.pptx?version=1&modificationDate=1479827487346&api=v2.) and [paper](http://www1.unece.org/stat/platform/download/attachments/129172661/HLG-MOS%20-%20IMS%20Design%20Guidelines.docx?version=1&modificationDate=1483952407804&api=v2.)

### XKOS content consumption 

Classification explorer https://github.com/UNECE/Classification-Explorer and Classification Explorer: Navigational Querying of Statistical Classifications

### What is a statistical classification, a correspondence table

(2004) Neuchâtel Terminology Model Classification database object types and their attributes Version 2.1 
https://www.dst.dk/ext/6008140099/0/ukraine/ENG_Neuchatel-Model-V2--pdf. 

Neuchâtel Terminology Model: Classification database object types and their attributes Revision 2013 http://unstats.un.org/unsd/class/intercop/expertgroup/2013/AC267-9.PDF 
* Answers to "implementations questionnaire": 14 NSOs (out of 18) using correspondence item and table

### Additional notes on specific aspects of XKOS

XKOS:Covers relates to for a particular XKOS:ClassificationLevel within a particular statistical classification (SKOS:ConceptScheme) is that level exclusive and exhaustive in regard to coverage.  If I pick something that should be able to be classified, will it classified to one, and only one, SKOS:Concept which belongs to that level.  This is a common property of well defined statistical classifications - as picked up in Neuchatel and GSIM. 
http://www1.unece.org/stat/platform/display/metis/Statistical+Classifications

### What was there before XKOS?

2001 Report of DDI Concept Management and Harmonization Group https://lists.w3.org/Archives/Public/public-gld-wg/2011Sep/att-0046/Report_of_DDI_Concept_Management_and_Harmonization_Group.docx

# SKOS 

The SKOS standard
* SKOS Core Homepage http://www.w3.org/2004/02/skos/core 
* SKOS Core Guide http://www.w3.org/TR/swbp-skos-core-guide 
* SKOS Core Vocabulary Specification http://www.w3.org/TR/swbp-skos-core-spec 

Papers, slides authored by Antoine Isaac https://www.asist.org/wp-content/uploads/2018/09/ASISTDCMI-Webinar-Slides-10-11-2018.pdf

SKOS: overview and modeling of controlled vocabularies https://www.asist.org/wp-content/uploads/2018/09/ASISTDCMI-Webinar-Slides-10-11-2018.pdf