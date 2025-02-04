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
Un métier.
Exemple : sculpteur, ouvrier, marchand, etc.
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
Une œuvre artistique précise du sculpteur. 
### Propriétés
nom ; type.
## Art movement
Le mouvement artistique auquel appartient l'oeuvre.
### Propriétés
nom ; définition.
## Award
Prix ou distinction reçu.
### Propriétés
nom ; type ; date du prix
### Pursuit
Avoir une occupation durant une certaine période. Classe temporalité.
## Relations
* Person est au centre. Person a une date et un lieu de naissance (Birth). 
* Person peut recevoir aucun ou plusieurs Award (1 -> 0..n). 
* Person peut créer plusieurs Artwork ( 1 -> n).
* Un ou plusieurs Artwork peuvent appartenir à un ou plusieurs Art Movement (n -> n). Liaison grâce à une table Artwork_ArtMovement.
* Une Person peut poursuivre plusieurs activités (Pursuit).
* Une Person (1) a un père et une mère. Un père ou une mère peut avoir plusieurs enfants (n)

