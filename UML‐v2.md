# Animal
## Composition :
* Animal et ses Tête, Corps et Membres :
*La composition est utilisée car ces éléments (Tête, Corps, Membres) sont des parties essentielles d’un Animal. Ces parties ne peuvent pas exister indépendamment de l’Animal. Par exemple, une Tête seule n’a pas de sens en dehors du contexte d’un Animal.
* Si un Animal est supprimé, ses Tête, Corps et Membres doivent également être supprimés automatiquement, car leur cycle de vie est lié.
* Implémentation : Les instances de Tête, Corps et Membres sont créées à l'intérieur du constructeur de la classe Animal.

## Agrégation :
* Animal et Habitat :
* Une agrégation est utilisée car un Habitat peut exister indépendamment des Animaux qui y vivent. Par exemple, un enclos ou une forêt continue d’exister même si aucun Animal ne s’y trouve.
* La relation est plus faible que la composition, car un Habitat n’est pas une partie essentielle de l’Animal.
* Implémentation : L'Habitat est instancié en dehors de la classe Animal et passé comme paramètre au constructeur.

## Cardinalité :
* Chaque Animal a :
* 1 Tête et 1 Corps (relation 1..1) : Cela signifie qu'il ne peut exister qu'une seule Tête et un seul Corps par Animal.
* 0 ou plusieurs Membres (relation 0..*) : Certains Animaux peuvent ne pas avoir de membres (par exemple, un serpent), tandis que d'autres peuvent en avoir plusieurs (par exemple, un insecte).
*Un Habitat peut contenir plusieurs Animaux (relation 0..n) : Plusieurs Animaux peuvent partager le même Habitat, comme plusieurs Lapins vivant dans le même enclos.


# Classe

## Composition :
* Classe et Eleves, Classe et Professeur :
* La relation est une composition car les Eleves et le Professeur sont des parties intégrantes d’une Classe. Une Classe ne peut pas exister sans au moins un Professeur et un Eleve. Si la Classe est supprimée, la relation avec les Eleves et le Professeur disparaît.
* Implémentation : Les listes d’Eleves et l’attribut Professeur sont créés et gérés directement dans la classe Classe.

## Association :
* Classe et Coordonnees :
* Une association est utilisée ici car les Coordonnees (adresse, téléphone) sont des propriétés d’un Eleve, d’un Professeur ou d’une Classe. Cette relation est simple et ne dépend pas du cycle de vie des objets.
* Implémentation : Les coordonnées sont représentées par un attribut ou une instance de la classe Coordonnees.

## Cardinalité :

* 1 Professeur par Classe (relation 1..1) : Chaque Classe doit avoir exactement un Professeur.
* De 1 à 30 Eleves par Classe (relation 1..30) : Une classe peut contenir entre 1 et 30 élèves, ce qui impose une contrainte sur la liste des élèves.


# Email
## Composition :

* Email et FichiersJoints :
* Une composition est utilisée car les fichiers joints font partie intégrante d’un Email. Un FichierJoint n’a pas d’existence en dehors du contexte de l’Email. Si un Email est supprimé, ses fichiers joints doivent également être supprimés.
* Implémentation : Les FichiersJoints sont gérés par une liste dans la classe Email, et ces instances sont créées et ajoutées uniquement dans le contexte d’un Email.

## Cardinalité :

* 0 ou plusieurs FichiersJoints par Email (relation 0..*) : Un Email peut ne pas avoir de fichiers joints ou en avoir plusieurs, selon les besoins.

# Différence entre Agrégation et Composition au niveau du code : 
## Agrégation :
* Les objets agrégés (comme Habitat) sont instanciés avant d'être associés à la classe principale (Animal).

> class Habitat:
>     def __init__(self, type_habitat):
>         self.type_habitat = type_habitat

> class Animal:
>     def __init__(self, habitat):
>         self.habitat = habitat

## Composition :
* Les objets composés (comme Tête ou Corps) sont instanciés à l'intérieur de la classe principale.

> class Tete:
>     pass

> class Corps:
>     pass

> class Animal:
>     def __init__(self):
>         self.tete = Tete()
>         self.corps = Corps()

# Impact des cardinalités nulles sur le code : 
* Une cardinalité de 0..1 indique qu’un objet peut ne pas exister (valeur nulle) ou qu’il peut y avoir une seule instance associée.
* Cela est souvent représenté dans le code par un attribut qui peut être initialisé à None par défaut.
* Les cardinalités nulles nécessitent des vérifications (if None ..) pour éviter des erreurs .















