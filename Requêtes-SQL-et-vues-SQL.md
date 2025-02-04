# Requête 1 : person_awards 
## Définition
Cette requête SQL permet d'afficher les distinctions/prix reçus par une personne, ainsi que les dates des remises de prix. Grâce à cette requête, nous pouvons analyser si un artiste a reçu plusieurs prix ou non, ce qui nous permettra par la suite de mettre cet aspect en lien avec des caractéristiques comme le niveau de formation ou l'origine familiale. 

Export csv disponible [ici](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/tree/main/base%20de%20donn%C3%A9es%20csv). Format Excel disponible [ici](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/tree/main/excel%20csv).
Vues SQL disponibles dans la [base de données](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/blob/main/Sculpteurs-du-XXe-siecle.db).

### Code
```
SELECT person_name AS person_name,
       award_name AS award_name,
       a.award_date
  FROM award a
       JOIN
       person p ON a.fk_person = p.pk_person
```
# Requête 2 : person_artwork
## Définition
Cette requête SQL permet de mettre en évidence une liste d'œuvres d'art et les artistes associés. Elle nous permet d'observer chaque œuvre avec le nom de l'artiste qui l'a créée, ce qui nous donne une vue d'ensemble de la production et du thème de l'œuvre. Nous pourrons analyser cela en lien avec les autres caractéristiques.  

Export csv disponible [ici](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/tree/main/base%20de%20donn%C3%A9es%20csv). Format Excel disponible [ici](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/tree/main/excel%20csv).
Vues SQL disponibles dans la [base de données](https://github.com/lmaiahm/Sculpteurs-du-XXe-siecle/blob/main/Sculpteurs-du-XXe-siecle.db).

### Code
```
SELECT 
    artwork_name AS artwork_name,
    person_name AS person_name
FROM artwork a
JOIN person p ON a.fk_person = p.pk_person
```