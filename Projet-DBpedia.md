## Listes DBpedia
* https://dbpedia.org/page/List_of_sculptors
## Requêtes SPARQL
### Requête : Liste totale des sculpteurs dans List_of_sculptors
Cette requête SPARQL nous permet d'avoir le nombre total de sculpteurs listés dans List_of_sculptors de DBPedia. 
Le résultat de la requête est le nombre de personnes sur la liste de sculpteurs de DBPedia.  
= 1491
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
dbr:List_of_sculptors ?p ?o1.
?o1 a dbo:Person.
  }
```
### Requête : Liste de sculpteurs nés entre 1901 et 2000 dans List_of_sculptors
Cette requête SPARQL nous permet d'avoir le nombre total de sculpteurs nés entre 1901 et 2000 listés dans List_of_sculptors de DBPedia. 
= 512
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbp: <http://dbpedia.org/property/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?eff)
WHERE { 
dbr:List_of_sculptors ?p ?o1.
?o1 a dbo:Person;
  dbp:birthDate ?birthDate.
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
FILTER ( (?birthYear >= 1901
#            && ?birthYear < 2000
 ) ) 
      }
```
