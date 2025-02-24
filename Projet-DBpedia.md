### Listes DBpedia
* https://dbpedia.org/page/List_of_sculptors
# Requêtes SPARQL
Liste de sculpteurs dans DBPedia https://dbpedia.org/page/List_of_sculptors
## Requête : Liste totale des sculpteurs dans List_of_sculptors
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