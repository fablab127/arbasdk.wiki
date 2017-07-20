Ces explications indiquent comment programmer Arbalet via le notebook.

## Introduction au fonctionnement du notebook Python

> **Attention** : le notebook et le séquenceur d'applications sont ioncompatibles l'un avec l'autre. Il faut que l'un soit fermé pour pouvoir démarré l'autre. Le séquenceur se ferme automatiquement en quittant la fenêtre de journal, mais le notebook, lui, nécessite que vous mettiez les mains dans le camboui (c'est le but), il faut appeler la fonction `close()`.

Pour démarrer le notebook, double-cliquer sur l'icône _Arbalet Notebook_ sur le bureau. Le notebook et sa liste de notes (s'il y en a), s'ouvre dans un navagateur.

Le notebook Arbalet comprend déjà trois notes qui correspondent à trois tutoriels. Ces tutoriels comprennent du code Python et aussi des explications, tous logés dans des cellules. Chaque cellule peut être exécutée indépedemment les unes des autres, c'est à dire que l'ordinateur exécute l'action indiquée dans la cellule. C'est comme ça qu'on peut observer le fonctionnement d'un programme pas-à-pas, en exécutant des cellules pas-à-pas, à notre propre rythme.

Voici ci-dessous à quoi ressemble un notebook une fois ouvert, mais ouvrez plutôt le vôtre pour mieux vous rendre compte.

![Capture d'écran d'un Notebook Python](https://blog.domski.pl/wp-content/uploads/2016/03/ipython_notebook.png)

Chaque cellule est débute par le préfixe `In [numéro]`. Dans ce préfixe _In_ indique le début de la cellule et le numéro entre crochets indique l'ordre dans lequel les cellules sont exécutées. Si la cellule ne comprend aucun numéro c'est qu'elle n'a pas encore été exécutée. Par exemple `In [12]` signifie que la cellule en face est la douzième qui a été exécutée. La dernière cellule exécutée est donc celle avec le plus grand numéro.

Pour exécuter une cellule il faut appuyer sur **Majuscule + Entrée**. Appuyer sur Entrée uniquement a pour effet d'insérer un retour à la ligne dans la cellule. Si cette cellule produit un résultat, il s'affiche juste en dessous, en face du préfixe `Out [numéro]`. Si cette cellule retourne une erreur, elle s'affiche au même endroit. Dans ce cas il est possible de corriger l'erreur et rééexécuter la cellule fautive.

Les erreurs sont des [exceptions Python](https://openclassrooms.com/courses/les-exceptions-9). Elles sont assez verbeuses pour donner un maximum d'informations sur l'origine de l'erreur. Toutes les informations d'erreur ne sont pas forcément utiles pour vous aider à déboguer votre programme, focalisez-vous surtout sur la toute dernière ligne de l'erreur, c'est généralement la plus importante.

## Fonctionnement du Notebook Python personnalisé pour Arbalet 127
Les trois tutoriels en anglais dans le notebooks sont une bonne base pour débuter. Suivez-les pas à pas en exécutant les cellules, puis modifiez les couleurs ou les variables pour changer le comportement ...

## Enregistrement et remise à zéro des notes
Chaque note peut être enregistrée en utilisant l'icône d'enregistrement. Le menu `File` > `Rename` permet de lui donner un nom, sinon son nom par défaut est `Untitled`, ce qui veut dire `SansTitre`.

Les tutoriels étant des notes comme les autres, ils peuvent être écrasés par les utilisateurs. Pour tout remettre à zéro ouvrir un terminal puis copier/coller la ligne suivante :
```
cd ~/Arbalet/arbadoc && git reset --hard
```
Appuyer ensuite sur entrée. Les trois notes qui correspondent au tutoriels seront remises à zéro et les autres créations enregistrées sous un nom différent seront préservées.

## Que faire avec Arbalet ?
Après avoir expérimenté sur les tutoriels et fait quelques modifications de couleurs, créez votre propre programme. Avez-vous besoin d'idées ? En voici suelques unes :

**Animations statiques** (qui ne bougent pas)
* FACILE : Dessinez le drapeau de votre pays.
* FACILE : Pouvez-vous dessiner un cadre à Arbalet qui fait tout le tour ? Une énorme croix au centre ?
* FACILE : Pouvez-vous écrire du texte ? 

**Animations dynamiques** (qui nécessitent de faire intervenir le temps via `time.sleep`):
* MEDIUM: Dessinez le drapeau de votre pays, mais cette fois-ci animez-le pour qu'il apparaisse petit à petit, par exemple, d'abord la bande bleue qui glisse de haut en bas, puis la banche blanche qui glisse, puis la bande rouge idem
* MEDIUM: Imitez une lumière de sirène de police américaine bleue-rouge ou un K-2000
* MEDIUM: Pouvez-vous créer une balle qui se promène et rebondit le long des parois ? Ajoutez ensuite le contrôle de la direction de cette balle avec le joystick.

