# 1. Installer les dépendances
## 1.1. Sous Windows
Le support sous Windows est encore expérimental, mais les fonctionnalités principales fonctionnent, bien que légèrement plus compliquées à installer que sous Linux. Voici les premières étapes :

* Installer [Python 2 pour Windows](https://www.python.org/downloads/windows/) (V2.7.x), ne pas oublier de cocher la case "**Ajouter Python au PATH**" lors de l'installation
* Installer [git pour Windows](https://git-scm.com/download/win)

Ensuite ouvrir le "_git bash prompt_" à partir de son icône dans le menu Windows. Ceci ouvre un terminal compatible avec un grand nombre d'outils Linux.

Continuer l'installation dans le terminal :
* Installer [pygame pour Windows](http://pygame.org/download.shtml) en tapant la commande `pip2 install pygame` (Appuyer sur ENTRER pour valider la commande)

* Installer [jupyter](https://jupyter.org/) en tapant la commande`pip2 install jupyter` (Appuyer sur ENTRER pour valider la commande)

Vous pouvez ensuite continuer à installer le SDK et les applications, toujours à partir de ce terminal, avec les lignes de commandes suivantes :
```
~ $ mkdir Arbalet && cd Arbalet
~/Arbalet $ git clone --recursive https://github.com/fablab127/arbasdk.git -b dev
~/Arbalet $ git clone https://github.com/fablab127/arbapps.git -b dev
~/Arbalet $ git clone https://github.com/fablab127/arbadoc.git -b dev
```
Après avoir télécharger le logiciel Arbalet nous allons installer le SDK Arbalet (Software Development Kit) :
```
~/Arbalet $ cd arbasdk
~/Arbalet/arbasdk $ pip2 install . 
```
Les applications Arbalet (animations, jeux, ...) peuvent également être installées, pour ce faire :
```
~/Arbalet $ cd arbapps
~/Arbalet/arbapps $ pip2 install .  
```
En sachant que si des erreurs surviennent en clônant les dépôts (`git clone`), éliminez le suffixe `.git` dans l'URL et ressayez

## 1.2 Sous Linux
Les distributions testées sont : Ubuntu 14.04 x64, Ubuntu 16.04, Linux Mint x64, Raspbian Jessie, mais l'installation devrait bien se passer sur n'importe quelle plateforme Linux en adaptant les commandes à celle-ci.

D'abord installer les dépendances :
```
sudo apt-get install git python2.7 python-setuptools jupyter-notebook python-pygame python-numpy python-xlib python-bottle python-opencv python-pyaudio libportaudio-dev python-dev
```

# 2. Installer le SDK et les applications
Télécharger le logiciel Arbalet avec les lignes de commandes suivantes :
```
~ $ mkdir Arbalet && cd Arbalet
~/Arbalet $ git clone --recursive https://github.com/fablab127/arbasdk.git -b dev
~/Arbalet $ git clone https://github.com/fablab127/arbapps.git -b dev
~/Arbalet $ git clone https://github.com/fablab127/arbadoc.git -b dev
```
Ensuite installer le SDK Arbalet (Software Development Kit) :
```
~/Arbalet $ cd arbasdk
~/Arbalet/arbasdk $ sudo python setup.py install # You will be asked for your password to install these packages)
```
Les applications Arbalet (animations, jeux, ...) peuvent également être installées, pour ce faire :
```
~/Arbalet $ cd arbapps
~/Arbalet/arbapps $ sudo python setup.py install # You will be asked for your password to install these packages)
```

## Lancer une application
### Forme générale
Une fois que le SDK est installé, lancer une animation ou un jeu revient à taper une commande de la forme :
```
python -m arbalet.apps.une.application --un-certain-parametre=42 --standalone --hardware --no-gui
```
En quelques mots :
* `arbalet.apps.une.application` est le chemin hierarchique du module qui lance l'application que vous souhaitez
* Selon l'application, elle peut accepter des paramètre spécifiques (pour changer les couleurs, le niveau de difficulté, etc) ; ajoutez `--help` comme paramètre pour obtenir un résumé des paramètres disponibles
* Le paramètre optionnel `--no-gui` (identique au raccourci `-ng`) dit à Arbalet que vous ne voulez pas afficher la fenêtre de simulation (elle est affichée par défaut)
* Le paramètre optionnel `--hardware` (identique au raccourci `-w`) dit à Arbalet que vous voulez vous connecter au mur **Arbalet 127** directement via USB. 
* Le paramètre `--standalone` (identique au raccourci `-o`) dit à Arbalet qu'il doit lancer l'environnement complet qui permet à Arbalet de fonctionner. Sauf cas particulier il vous faut **toujours** ce paramètre.

### Exemples de commandes pour lancer des jeux ou animations
Essayez de taper ces commandes dans un terminal, avec les quelques paramètres proposés :
* `python -m arbalet.apps.colors -o` exécute une animation de type "Roue des couleurs", en simulation seulement
* Cette app accepte l'argument `-t` qui désigne un type d'animation colorée parmi plusieurs existantes, par exemple essayez aussi :
  *`python -m arbalet.apps.colors -t flashes -o`
  * `python -m arbalet.apps.colors -t gender -w -ng -o` (C'est un exemple sans simulation, connecté en USB)
* Jouer à Tetris en simulation: `python -m arbalet.apps.tetris -o`
* Jouer à Snake en simulation: `python -m arbalet.apps.snake -o`
* Visualiser une AI jouer auotmatiquement à SNake jsuqu'à perdre : `python -m arbalet.apps.snake.ai -o`
* Démarrez manuellement la lecture d'une musique sur Youtube, puis tapez cette commande pour visualiser le spectre audio en temps réel :
`python -m arbalet.apps.spectrum -o`
* Voulez-vous essayer Guitar Hero sur le mur Arbalet 127 ? Jouez à *Lights Hero*, tenez votre clavier comme une guitare et appuyez sur les touches F1 à F5 quand les notes arrivent en base de la piste. Pour démarrer :
`python -m arbalet.apps.lightshero -o`

Toutes les applications individuelles sont dans `arbalet.apps`, mais d'autres outils sont disponibles dans `arbalet.tools` :
* Faites fonctionner toutes les applications Arbalet en boucle (mode démo) grâce au séquenceur : `python -m arbalet.tools.sequencer -o`. Appuyez sur le bouton `back` du joystick pour changer d'application ou sur `start` pour redémarrer la même applicaiton (rejouer). 
* Démarrez le serveur [Snap](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbasnap) pour programmer Arbalet 127 grâce au langage de programmation visuel Snap équivalent à Scratch : `python -m arbalet.tools.snap -o`. Plus d'info [ici](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbasnap).

# 3. Maintenant je veux créer mon app
## Prendre en main le SDK Python 2.7 avec Jupyter
Pour prendre en main le SDK Python, commencez par suivre les 3 tutoriaux basiques pour Python. Ce sont des scripts interactifs qui permettent d'exécuter chaque ligne de code dans une cellule. Si vous visualisez le tutoriel en ligne vous pouvez le lire mais pas l'exécuter. Pour l'exécuter sur votre ordinateur taper :
```
~ $ cd ~/Arbalet/arbadoc/notebooks/en
~/Arbalet/arbadoc/notebooks/en $ jupyter notebook
# Votre navigateur Web devrait s'ouvrir automatiquement, cliquez sur le premier tutoriel
```
Si vous souhaitez uniquement lire les tutoriels en ligne, cliquez ici :

* [1. Prise en main](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/1.getting_started.ipynb)
* [2. Pixels, taille et couleurs](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/2.pixels_size_and_colors.ipynb)
* [3. Créer une app autonome](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/3.create_an_arbapp.ipynb)

## Créez un raccourci Jupyter Notebook sur votre bureau
Sous Windows copiez/coller un raccourci existant puis faîtes clic droit > Propriétés.
Dans la cible, indiquez le chemin vers le fichier EXE de jupyter notebook.
Dans `S'exécute dans`, indiquez le chemin vers `Arbalet/arbadoc/notebooks/en`
Cliquez sur le bouton de changement d'icône pour mettre [celui-ci](https://avatars1.githubusercontent.com/u/12650348) et ainsi le reconnaître plus facilement.