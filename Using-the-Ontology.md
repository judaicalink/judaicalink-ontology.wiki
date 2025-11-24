The ontology can be used in:

RDF triple stores (Fuseki, Virtuoso, GraphDB)

Linked Data pipelines

Python RDF workflows

Django + rdflib integrations

SPARQL queries

Data modelling & annotation tasks

1. Import the Ontology
```
@prefix jl: <http://data.judaicalink.org/ontology/> .

<http://example.org/person/1> a jl:Person ;
    jl:name "John Doe" ;
    jl:birthDate "1900-01-15"^^xsd:date .
```

2. Use the ontology with rdflib
```
from rdflib import Graph

g = Graph()
g.parse("https://ontology.judaicalink.org/jl.ttl")

for s, p, o in g:
    print(s, p, o)
```

3. Use the ontology in SPARQL
```
PREFIX jl: <http://data.judaicalink.org/ontology/>

SELECT ?person ?name
WHERE {
  ?person a jl:Person ;
          jl:name ?name .
}
LIMIT 50
```

4. Use SKOS vocabularies
```
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix jlrole: <http://ontology.judaicalink.org/vocab/roles/> .

<http://example.org/person/12> a jl:Person ;
    jl:hasRole jlrole:Rabbi .

```