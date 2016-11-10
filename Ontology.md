# Ontology/Data Model - LODSTOCK

The ontology/data model has the purpose of describing how and when the data flows within the platform, types of transformations (and associated workflows), the provenance information (agent and ETL processes performed) and other meta data.

A general use case is represented in Figure 1 where we can depict several parts:
* ETL processes associated with the specific steps and workflows - see [ETL Workflow](https://github.com/ATTX-project/ATTX-project.github.io/wiki/ETL-Workflow) for more details
* Provenance Data Graph - which depicts provenance information specific to each workflow, data set etc.
* Working Data Graph - contains both inferred and explicit relationships between domain data
* Dissemination Data Graph - Data Graph distributed via the APIs

![Figure 1. Ontology Use Cases Flow](https://rawgit.com/ATTX-project/ATTX-project.github.io/master/images/ontology_usecase.svg)

Figure 1. Ontology Use Cases Flow

Reference ontologies:
* https://www.w3.org/TR/prov-o/
* https://www.w3.org/TR/vocab-org/
* https://www.w3.org/TR/void/
* http://www.opmw.org/model/OPMW/#
* http://www.sparontologies.net/ontologies/pwo/source.html
* http://vcvcomputing.com/provone/provone.html
* https://www.w3.org/ns/formats/ - Class URI for specific file formats
* http://purl.org/dc/terms/ - DC terms

Other models:
* https://www.usenix.org/conference/tapp13/technical-sessions/presentation/missier (D-PROV)
* http://wf4ever.github.io/ro/
* http://lov.okfn.org/dataset/lov/vocabs/kees
* http://lov.okfn.org/dataset/lov/vocabs/prvt
* http://www.sparontologies.net/ontologies/fabio/source.html
* http://www.ontologydesignpatterns.org/ont/dul/DUL.owl
