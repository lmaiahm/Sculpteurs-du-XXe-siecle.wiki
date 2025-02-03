Commentaire et exemples du modèle conceptuel.

## Person
Tout être humain. Dans le cadre de cette recherche, ce sont les sculpteurs du XXe siècle et leurs parents.
### Propriétés
nom ; genre ; date de décès. Il s'agit d'une classe objet (persistent item).
## Appellation
Tous les types de pseudonymes des sculpteurs.
### Propriétés
nom ; sources.
## Birth
Date de naissance d'une personne.
### Propriétés 
date ; sources.
## Geographical place
Lieu géographique où est née la personne ; lieu géographique de la formation de la personne.
### Propriétés
nom ; définition ; longitude ; latitude.
### Relation
Relation : _Geographical place_ has type _Geographical place type_.
## Occupation
Un métier dans le domaine artistique.
Exemple : sculpteur, peintre, photographe, etc.
### Propriétés
nom ; définition.
## Organisation
Organisation ou académie à laquelle appartient le sculpteur.
### Propriétés
nom ; type.
## Education
Tous les types de formation artistique (autodidacte, académie, école d'art, ...).
### Propriétés
nom ; type.
## Artwork
L'œuvre artistique du sculpteur. 
### Propriétés
nom ; type.
## Art movement
Le mouvement artistique auquel appartient le sculpteur.
### Propriétés
nom ; définition.
## Award
Prix ou distinction reçu.
### Propriétés
nom ; type ; date du prix
### Pursuit
Avoir une occupation durant une certaine période. Classe temporalité.