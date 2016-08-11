Welcome to the tutorial website for the tutorial "Bio-ontologies and their role in analyzing personal genome data". The tutorial will initially be presented at [ECCB 2016](http://www.eccb2016.org/) on 4 September 2016.

# Aim

The aim of the tutorial is to introduce recent advances in **using biomedical ontologies for data analysis**, in particular for the **interpretation of personal genome data** and identifying **causal variants** underlying a phenotype or disease.

# Target audience

The tutorial is aimed at **computational biologists** and (bio-)medical **informaticians** interested in incorporating ontologies, in particular phenotype ontologies, into their analysis pipelines. **Clinicians**, **biologists**, and **pharmacologists** with basic informatics expertise will also find the course accessible and useful.

# Presenters

* [Dr Paul N Schofield](http://www.pdn.cam.ac.uk/directory/paul-schofield), University Reader in Biomedical Informatics, Department of Physiology, Development and Neuroscience, University of Cambridge
* [Prof Robert Hoehndorf](http://leechuck.de), Assistant Professor of Computer Science, Computational Bioscience Research Center, King Abdullah University of Science and Technology
* [Prof Georgios V Gkoutos](http://www.birmingham.ac.uk/staff/profiles/cancer-genomic/gkoutos-georgios.aspx), Professor of Clinical Bioinformatics, College of Medical and Dental Sciences, Institute of Cancer and Genomic Sciences, Centre for Computational Biology, University of Birmingham
* Ms Imene Boudellioua, PhD student, Computational Bioscience Research Center, King Abdullah University of Science and Technology

# Tutorial outline

| **Time** | **Topic** | **Presenter** | **Slides** | **Lecture materials, additional reading** |
|---	|---:|---	|--- |---:|
| 9:00-9:30 | Welcome and introduction; the role of ontologies in biology, biomedicine and disease genetics | Paul Schofield | tbd | [The role of ontologies in biological and biomedical research: a functional perspective](http://bib.oxfordjournals.org/content/16/6/1069) |
| 9:30-10:00 | Ontology Basics: classes, relations, axioms; relations between ontologies and graphs; the Web Ontology Language (OWL) | Robert Hoehndorf | tbd | [Relations as patterns: bridging the gap between OBO and OWL](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-441)|
| 10:00-10:30 | Finding, building and using ontologies (1): ontology repositories | Luke Slater | tbd | [Aber-OWL: a framework for ontology-based data access in biology](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-015-0456-9)|
| 10:30-11:00 | Coffee Break | all | | |
| 11:00-11:45 | Finding, building and using ontologies (2): editing ontologies with Protege; reasoning with ontologies | Luke Slater | tbd | [Aber-OWL: a framework for ontology-based data access in biology](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-015-0456-9)|
| 11:00-12:30 | Phenotype ontologies: PATO and EQ | George Gkoutos | tbd | [Building mouse phenotype ontologies](http://www.ncbi.nlm.nih.gov/pubmed/14992502) |
| 12:30-13:30 | Lunch break | All | | [Diet and Weight Management](http://www.webmd.com/diet/) |
| 13:30-14:15 | Informatics of phenotype ontologies, computational analysis of phenotype data | Robert Hoehndorf |[Lecture slides](https://github.com/bio-ontology-research-group/ontology-and-phenotype-tutorial/raw/master/informatics-of-phenotypes/informatics.pdf) | [PhenomeNET: a whole-phenome approach to disease gene discovery](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3185433/)|
| 14:15-15:00 | The role of ontologies in the analysis of personal genome data | Imene Boudellioua | tbd | [Improved exome prioritization of disease genes through cross-species phenotype comparison](http://genome.cshlp.org/content/24/2/340.long) |
|15:00-15:30 | Coffee Break | all | | |
|15:30-16:15 | Complex diseases, physiology, disease modules and networks | Paul Schofield | tbd | |
| 16:15-17:00 | Discussion: discuss problems brought up by the audience; ontologies and the EHR; ontology mapping | all | tbd | |

# Participant Requirements

All participants must have a laptop with Protege installed and a web browser to access BioPortal and AberOWL.

# Materials

Here you will soon find all materials developed for the tutorial, including slides, lecture notes, software tools and reading material.

## Slides

## Lecture notes

## Worksheets

Worksheets contain small problems to be solved in the tutorial.

1. Finding and browsing an ontology
2. Editing an ontology in Protege: understanding classes, relations and axioms
3. Annotating with the Phenotype and Trait Ontology (PATO) and the Entity-Quality (EQ) formalism.
4. Generating a phenotype ontology from EQ annotations
5. Finding causal variants in personal genome sequences: analyzing a Variant Call Format (VCF) file

## Software and libraries

Working with ontologies:
* [Protege Ontology Editor](http://protege.stanford.edu/)
* [BioPortal](http://bioportal.bioontology.org)
* [AberOWL](http://aber-owl.net)

Ontology Matching:
* [AgreementMaker Light](https://github.com/AgreementMakerLight)

Analyzing genomic data with ontologies:
* [Exomiser](http://www.sanger.ac.uk/science/tools/exomiser)
* [PhenomeNET](http://phenomebrowser.net)

Libraries, mainly for developers (optional, not required for the tutorial):
* [OWL API](http://owlapi.sourceforge.net)
* [ELK Reasoner](https://github.com/liveontologies/elk-reasoner)
* [Semantic Measures Library](http://www.semantic-measures-library.org/)

## Additional reading material

# Contact

For any questions related to the tutorial, or requests for topics to cover in the course, please send a mail to [phenotype-ontology-tutorial@googlegroups.com](mailto:phenotype-ontology-tutorial@googlegroups.com). The mailinglist will remain active after the tutorial and can be used for post-tutorial discussions.