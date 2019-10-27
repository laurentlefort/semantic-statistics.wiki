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

The European NSOs using XKOS have adapted earlier work on an XML-based format known as CLASET for their publication on the Eurostat RAMON (Reference And Management Of Nomenclature) server:
* RAMON home page: https://ec.europa.eu/eurostat/ramon/index.cfm?TargetUrl=DSP_PUB_WELC 
* CLASET home page: https://ec.europa.eu/eurostat/ramon/miscellaneous/index.cfm?TargetUrl=DSP_CLASET_PAGE#toolbox
* Eurostat (2004) CLASET an EDI  format for exchanging classifications  https://www.unece.org/fileadmin/DAM/stats/documents/2004/02/metis/wp.26.e.pdf (Annex 1: succinct UML model) 

_The CLASET home page also contains the design documentation for CLASET (different modelling notations were used at the time for it like MERISE or UML). It is worth noting that not all the features of CLASET described there have been ported into XKOS_

The home page for XKOS is http://www.ddialliance.org/Specification/RDF/XKOS

The GitHub repository for XKOS is https://github.com/linked-statistics/xkos

Franck Cotton (INSEE) has shared some Java and XSL tools to produce XKOS (including some which use CLASET as an intermediate transformation step) via https://github.com/FranckCo/Stamina/

Node.js implementation for XKOS content browsing: Classification explorer https://github.com/UNECE/Classification-Explorer and T. Gjaltema and M. Scannapieco (eds) Classification Explorer: Navigational Querying of Statistical Classifications http://ceur-ws.org/Vol-1654/article-09.pdf

### Additional XKOS references

2011 Report of DDI Concept Management and Harmonization Group https://lists.w3.org/Archives/Public/public-gld-wg/2011Sep/att-0046/Report_of_DDI_Concept_Management_and_Harmonization_Group.docx _DDI-RDF alliance members motivations to start working on XKOS_

Franck Cotton XKOS (presentation at SemStats 2013) http://semstats.org/2013/content/extending-skos-for-describing-statistical-classifications/slideshow.pdf

Franck Cotton XKOS and how to use it http://eddi-conferences.eu/ocs/index.php/eddi/eddi14/paper/viewFile/152/105

Franck Cotton XKOS (presented at UNECE meeting, paper) https://www.unece.org/fileadmin/DAM/stats/documents/ece/ces/ge.40/2013/WP10.pdf

Examples of XKOS in action https://github.com/FranckCo/Stamina/tree/master/src/xsl (transformation)

ISTAT XKOS implementation
paper: http://dia.uniroma3.it/~maccioni/files/semstats2014.pdf
slides: http://semstats.org/2014/content/publishing-official-classifications-in-linked-open-data/slideshow.pdf

SemStats  2016 challenge: http://semstats.org/2016/challenge/classifications

HLG Modernising Stats (2016) Implementing Modern Stats Standards Linked Open Metadata Design Guidelines [slides](http://www1.unece.org/stat/platform/download/attachments/125436139/LinkedOpenMetadata2016HLGWorkshop.pptx?version=1&modificationDate=1479827487346&api=v2.) and [paper](http://www1.unece.org/stat/platform/download/attachments/129172661/HLG-MOS%20-%20IMS%20Design%20Guidelines.docx?version=1&modificationDate=1483952407804&api=v2.)

### Additional notes on specific aspects of XKOS

XKOS:Covers relates to for a particular XKOS:ClassificationLevel within a particular statistical classification (SKOS:ConceptScheme) is that level exclusive and exhaustive in regard to coverage.  If I pick something that should be able to be classified, will it classified to one, and only one, SKOS:Concept which belongs to that level.  This is a common property of well defined statistical classifications - as picked up in Neuchatel and GSIM. 
http://www1.unece.org/stat/platform/display/metis/Statistical+Classifications

### What is a statistical classification, a correspondence table

_The design of XKOS is motivated/influenced by formerly established best practices guidelines on Statistical classifications (see references below)_

(2004) Neuchâtel Terminology Model Classification database object types and their attributes Version 2.1 
https://www.dst.dk/ext/6008140099/0/ukraine/ENG_Neuchatel-Model-V2--pdf. 

Andrew Hancock, Chair, Expert Group on International Statistical Classifications (2013) Best Practice Guidelines for Developing International Statistical Classifications https://unstats.un.org/unsd/classifications/bestpractices/Best_practice_Nov_2013.pdf

Neuchâtel Terminology Model: Classification database object types and their attributes Revision 2013 http://unstats.un.org/unsd/class/intercop/expertgroup/2013/AC267-9.PDF 
* Answers to "implementations questionnaire": 14 NSOs (out of 18) using correspondence item and table

Guidelines on International Classifications for Agricultural Statistics
http://gsars.org/wp-content/uploads/2015/12/Guidelines-for-Int-Classifications-on-Agricultural-Statistics-web.pdf
* see sections 1 and 2 pp 1-29

### Quality of statistical classifications, Statistical classifications and coding

Different objectives
* homogeneity: each classification leaf corresponds to a sampled population of comparable size
* ease of coding: each classification leaf (and also upper nodes) are 'easy to code'

It is possible to have two coupled classifications: one mostly design to acquire data (ease of coding) and one designed to support analysis. For example, for International Trade data, the classification used for coding is based on Customs [Harmonised System](https://unstats.un.org/unsd/tradekb/Knowledgebase/50018/Harmonized-Commodity-Description-and-Coding-Systems-HS) (ABS uses [AHECC](https://www.abs.gov.au/ausstats/abs@.nsf/mf/1233.0) which is derived from HS). The analysts may use other classifications mapped to it like [SITC Revision 4](https://unstats.un.org/unsd/publication/SeriesM/SeriesM_34rev4E.pdf).

V. Bayram, A.H. Kroese, P. Struijs & A.J. Willeboordse (Statistics Netherlands) Model-based measures of homogeneity
* via Eurostat RAMON - Reference And Management Of Nomenclatures - Readings in Nomenclatures https://ec.europa.eu/eurostat/ramon/other_documents/index.cfm?TargetUrl=DSP_READINGS

Elizabeth Nicola Fortune (2018) Strengths and limitations of the draft classification of public health interventions in the World Health Organization’s  International Classification of Health Interventions: A developmental appraisal
https://ses.library.usyd.edu.au/bitstream/2123/19644/1/Fortune_EN_thesis.pdf PhD Thesis, University of Sydney 

Willenborg, L. (2012). Semantic networks for automatic coding. Statistics Netherlands, Discussion paper.
https://www.cbs.nl/-/media/imported/documents/2012/28/2012-13-x10-pub.pdf

### Issues associated to the Semantification of Statistical Classifications

_These references can be helpful to understand the reasons why a SKOS-based approach was preferred to an OWL2-based approach for implementing statistical classifications._

A. Rector, S. Schulz, J.-M. Rodrigues, C.G. Chute, H. Solbrig (2019) On beyond Gruber: “Ontologies” in today’s biomedical information systems and the limits of OWL, Journal of Biomedical Informatics https://doi.org/10.1016/j.yjbinx.2019.100002 

A. Rector's DL 2012 keynote What’s misssing?  DLs, OWL & the Ecology of Semantic Systems or 
“Ontologies don’t make the tea”  or “There’s more to KR than ontologies, or even logic”
http://dl.kr.org/dl2012/files/DL-2012-Rector-keynote.pptx

N. Luttenberger and J. Zedlitz (2017) Standard International Trade Classification—from Spreadsheet to OWL-2 Ontology
https://www.econstor.eu/bitstream/10419/162172/1/SITC%20Semantification%20revised.pdf

B. Parsia, T. Alsubait, J. Leo, V. Malaisé, S. Forge, M. Gregory, and A. Allen. "Lifting EMMeT to OWL getting the most from SKOS." In OWLEd 2015 http://cgi.csc.liv.ac.uk/~valli/OWLED2015/OWLED_2015_paper_9.pdf
_It is possible to 'lift' SKOS content into OWL but this must be done with care._

### Validation of XKOS classifications

_No references found so far for_
* _qSKOS extension to XKOS_
* _SHACL constraints for XKOS_


XKOS best practice: https://github.com/FranckCo/Stamina/blob/master/doc/xkos-best-practice.md SPARQL queries for XKOS content validation

C. Mader, B. Haslhofer, and A. Isaac (2012) Finding Quality Issues in SKOS Vocabularies https://eprints.cs.univie.ac.at/3444/1/finding_skos_quality_issues.pdf (= qSkos)



# SKOS 

The SKOS standard
* SKOS Core Homepage http://www.w3.org/2004/02/skos/core 
* SKOS Core Guide http://www.w3.org/TR/swbp-skos-core-guide 
* SKOS Core Vocabulary Specification http://www.w3.org/TR/swbp-skos-core-spec 

Papers, slides authored by Antoine Isaac https://www.asist.org/wp-content/uploads/2018/09/ASISTDCMI-Webinar-Slides-10-11-2018.pdf

SKOS: overview and modeling of controlled vocabularies https://www.asist.org/wp-content/uploads/2018/09/ASISTDCMI-Webinar-Slides-10-11-2018.pdf

