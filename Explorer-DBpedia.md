# Requêtes SPARQL
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
dbr:List_of_sculptors ?p ?o1.
?o1 a dbo:Person.
  }
```