# Animal

* Animal possède une Tête :

* Une relation de composition (losange plein) : La Tête fait partie de l'Animal et ne peut pas exister sans lui.
* Animal possède un Corps :

* Une autre relation de composition : Le Corps est une partie essentielle de l'Animal, donc il disparaît si l'Animal est supprimé.
* Animal possède des Membres :

* Une relation de composition multiple : Un Animal peut avoir plusieurs Membres (pattes, ailes, etc.). Ces Membres appartiennent à l'Animal et ne peuvent pas exister indépendamment.
* Animal habite dans un Habitat :

* Une relation d'agrégation (losange vide) : L'Animal est lié à un Habitat, mais l'Habitat peut exister même s'il n'y a pas d'animaux.
* Lapin hérite de Animal :

* Une relation d'héritage (flèche vide) : Le Lapin est un type spécifique d'Animal. Il hérite de toutes les propriétés et méthodes de la classe Animal.
* Mouton hérite de Animal :

* Même logique que pour le Lapin : Le Mouton est un autre type d'Animal qui hérite des propriétés et méthodes de la classe Animal.
* Cardinalité dans les relations :

* 1 Tête et 1 Corps par Animal : Chaque Animal possède exactement une Tête et un Corps.
* 0 ou plusieurs Membres par Animal : Un Animal peut avoir plusieurs Membres (ou aucun, dans certains cas particuliers).
* Un Habitat peut accueillir plusieurs Animaux : Un Habitat peut contenir plusieurs Animaux (relation "0..n").



# Etudiant 


Association entre Personne et Coordonnees :

La classe Personne possède une relation d'association avec Coordonnees, représentée par l'attribut coordonnees. Cela signifie que chaque instance de Personne a des coordonnées (adresse et téléphone) associées.
Héritage :

Eleve hérite de Personne : Chaque étudiant (élève) est une personne et possède les mêmes attributs (etatCivil, coordonnees), mais il peut également être spécialisé si besoin.
Professeur hérite de Personne : De manière similaire, chaque professeur est aussi une personne et partage les mêmes propriétés, avec une possibilité d'extension.
Relation entre Classe et Professeur :

Une classe contient exactement un professeur. Cette relation est modélisée par l'attribut professeur dans la classe Classe.
Relation entre Classe et Eleve :

Une classe peut contenir de 1 à 30 élèves. Cette relation est implémentée via l'attribut eleves dans la classe Classe, qui est une liste. La méthode ajouter_eleve permet de gérer cette relation en ajoutant des élèves tout en respectant la contrainte de 30 maximum.
Cardinalité :

Entre Classe et Eleve : Une classe peut avoir de 1 à 30 élèves (cardinalité 1..30).
Entre Classe et Professeur : Une classe est associée à exactement un professeur (cardinalité 1..1).
Entre Personne et Coordonnees : Chaque personne possède exactement un ensemble de coordonnées (cardinalité 1..1).

# Email

Nature de la relation :

Composition :
Le losange noir sur le côté de la classe Email indique que l'email est responsable de la gestion des fichiers joints.
Si un email est supprimé, les fichiers joints associés seront également supprimés.
Un fichier joint n'a de sens que dans le contexte d'un email. Par exemple, un fichier "document.pdf" joint à un email n'a pas d'existence en dehors de cet email.
Cardinalité :

1 côté Email :
Un fichier joint appartient toujours à un seul email.
Cela signifie qu'un fichier attaché ne peut pas exister dans plusieurs emails en même temps.
0..* côté FichierJoint :
Un email peut avoir aucun fichier joint ou plusieurs fichiers joints.
