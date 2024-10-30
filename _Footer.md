# PHENO
PHENO seamlessly integrates the MIAPPE standard for comprehensive data annotation with the BrAPI framework for data exchange. This combination empowers researchers to capture essential metadata, ensuring data quality and reproducibility. By providing a structured approach to data management, PHENO accelerates the discovery process and makes data-driven insights easier to obtain.


## Data Submission
PHENO provides a user-friendly interface that simplifies metadata annotation creation and submission, eliminating the need for extensive technological expertise, OntoBrAPI. 

Details and tutorial on [read the docs](https://pheno-docs.readthedocs.io/en/latest/).



## Data Storage
The data storage and curation module handles curation and access to the submitted datasets. This module is useful for data curators, who can access the user interface to validate and manage the access policies. It is not publicly accessible to users without a curator role.



## Data Sharing
Data sharing is done through the set of BrAPI calls using a RESTful server. The server receives the request and routes it to query the appropriate attributes and build the predefined JSON response defined in BrAPI.


