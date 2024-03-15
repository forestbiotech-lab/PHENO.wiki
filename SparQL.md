## Introdution to using SparQL

Open Interactive SQL (iSQL)[http://localhost:8890/sparql] to access the Query editor 

### Load OWL file from URL:
```SQL
  SPARQL LOAD <https://raw.githubusercontent.com/MIAPPE/MIAPPE-ontology/master/PPEO.owl>;
```

### Query loaded graph
Once that graph is loaded into virtuoso it can be queried.

``` SQL
SPARQL
DEFINE get:soft "replace" 
SELECT DISTINCT * 
FROM <http://purl.org/ppeo/PPEO.owl#> 
WHERE 
  {
    ?s ?p ?o
  }
```

### Setting up prefixes
The use of prefixes can simplify the writing of triples as the redundant URL is replaced by the defined prefix.

``` SQL
PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>
```


Add data to graph

```
SPARQL

PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>

 
INSERT INTO GRAPH miappe: {
   miappe:country <http://www.w3.org/2001/XMLSchema#string> "Portugal"
}
```


### Query the data
``` SQL
SPARQL

PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>

SELECT DISTINCT * 
FROM <http://purl.org/ppeo/PPEO.owl#> 
WHERE 
  {
    miappe:country ?p ?o
  }
```

### Adding a triple to a graph

``` SQL

PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
 

INSERT INTO GRAPH miappe: {
   miappe:hasIdentifier xsd:string  "353"

}
```

Or adding multiple triples
``` SQL
PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdf: <http://www.w3.org/2000/01/rdf-schema#> 

INSERT INTO GRAPH miappe:{
   miappe:N353 a miappe:study . 
   miappe:hasIdentifier rdf:subClassOf miappe:N353 .
   miappe:hasIdentifier xsd:string  "353" .
   miappe:obs_unit_1 a miappe:observation_unit .   
   miappe:obs_unit_1 miappe:partOf miappe:N353 .
   miappe:hasIdentifier rdf:subClassOf miappe:obs_unit_1 .
   miappe:hasInternalIdentifier rdf:subClassOf miappe:hasIdentifier .
   miappe:hasInternalIdentifier xsd:string "1" .
}
```

### Searching in created graph

``` sql

PREFIX miappe: <http://purl.org/ppeo/PPEO.owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdf: <http://www.w3.org/2000/01/rdf-schema#> 

SELECT ?s ?p ?o ?d from miappe:
WHERE {
   miappe:hasIdentifier ?p ?o .
   miappe:hasInternalIdentifier ?p ?d .
}

```