En démarrant l'ordinateur de pilotage, on trouve deux icônes sur le bureau :

* Le **séquenceur d'application**, qui permet de faire fonctionner les appplications existantes (jeux et animations lumineuses)
* Le **notebook** (bloc-notes), qui permet de créer les siennes, avec un langage de programmation

Le séquenceur et le notebook doivent être démarrés exclusivement l'un de l'autre. Il faut fermer le premier avant d'ouvrir le second, sans quoi les deux essayeront d'afficher des couleurs différentes sur Arbalet, et ça se apssera mal (ne pensez pas que les couleurs vont se superposer ce serait trop facile, il va juste y avoir des erreurs).

## Le séquenceur d'application (le mode démo)
Un séquenceur désigne un programme qui suit une séquence. La séquence ici c'est la liste des applications Arbalet (les jeux et animations lumineuses). Le séquenceur Arbalet c'est un peu comme le mode démo de votre chaîne Hifi : il vous montre tout ce qu'il sait faire.

Concrètement le séquenceur démarre les applications, et les ferme si vous n'y jouez pas au bout d'un certain temps d'inactivité. A chaque fois qu'il ferme une application, il démarre la suivante, et ça continue infiniement. Si vous prenez la manette pour jouer par contre, le séquenceur vous laisse jouer, il ne passera à la suivante qu'une fois votre partie perdue ou que la manette redevient inactive.

Pour changer le comportement du séquenceur vous pouvez appuyer sur :
* **BACK** pour passer directement à l'application suivante
* **START** pour recommencer l'application courante depuis zéro (rejouer)

La séquence d'application est la suivante :

* **Lumière d'ambiance "Lagune"** : il s'agit d'une lumière d'ambiance bleue et blanche. Pour chaque pixel la vitesse de passage au blanc et du retour au bleu suit une fonction mathématique exponentielle;
* **Tetris** : vous pouvez prendre la manette et jouer avec les flèches directionnelles et n'importe quel bouton à droite pour tourner ; il y a un nombre infini de niveaux, les trois premiers niveaux ont tous une musique d'ambiance différente;
* **Lumière d'ambiance "roue des couleurs"** : cette lumière d'ambiance parcoure toute la roue des couleurs mais chaque pixel a une vitesse de parcours de la roue différente de celle de ses voisins, donannt lieu à une désynchronisation;
* **Snake (automatique)** : l'ordinateur joue à Snake tout seul. Les pixels blancs sont le reflet de la technique de jeu de l'ordinateur : chaque pixel a un score, plus il est élevé plus la case est blanche, le snake choisit ainsi le chemin avec le meilleur score
* **Snake (jouable)** : utilisez les flèches directionnelles de la manette pour jouer. Vous pouvez traverser les murs !
* **Horloge**
* **Lights Hero** : c'est un remix de Guitar Hero en version pixelisée ; une seul musqiue est disponible à ce jour. Il faut jouer avec les tous F1 à F5 du clavier, chaque touche correspond à une piste

Au lancement, le séquenceur affiche deux fenêtres :
* Une simulation de la matrice de LED
* Le journal, qui décrit ce qu'il se passe (principalement utilisé à des fins de déboguage)

La simulation est optionnelle, elle peut donc être fermée dans empêcher le séquenceur de fonctionner. Pour fermer le séquenceur il faut fermer le journal.

## Le notebook (programmation Python)
Le notebook permet de programmer soi-même arbalet en langage Python. "Notebook" veut dire "bloc-notes", car vous pouvez enregistrer plusieurs "notes" différentes à l'intérieur, chaque "note" est un programme Arbalet différent.

Au démarrage le notebook affiche le contenu du bloc-notes : il comporte 3 notes qui sont en fait les 3 tutoriels qui permettent aux utilisateurs de se faire la main avec la programmation sur Arbalet. Cliquer sur une note l'ouvre dans un nouvel onglet. Il est possible de créer une nouvelle note avec le bouton "New".

La programmation d'Arbalet en langage Python via le notebook est expliqué [dans un chapitre dédié](https://github.com/fablab127/arbasdk/wiki/Programmation-Python). 