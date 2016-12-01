# Components of the ETL process

The ETL Workflow consists of three main components as depicted in Figure 1:

* Ingestion and Mapping
* Processing
* Dissemination

Other ETL components could be added to the ETL stack with the purpose of ehancing the results. Examples include:
* NER for extracting Places, Organization etc.
* Data converters

![Figure 1. ETL Data Workflow](https://rawgit.com/ATTX-project/ATTX-project.github.io/master/images/etl_dataworkflow.svg)

Figure 1. ETL Data Workflow

***

Some of the uses of the ETL workflow include: inferencing, updating Public APIs, Transformation, updating ElasticSearch via the Graph (GM - Graph Manager component). Graph Manager component also can provide input to the ETL components further enrinching the information contained in the platform.

A draft overview on the platform components is provided in Figure 2.


![ETL Platform Component Workflow](https://rawgit.com/ATTX-project/ATTX-project.github.io/master/images/etl_componentworkflow.svg)

Figure 2. ETL Platform Component Workflow

#### References 

* https://github.com/pawl/awesome-etl#python