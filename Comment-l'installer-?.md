# 1. Installer les dépendances
## 1.1. Sous Windows
Le support sous Windows est encore expérimental, mais les fonctionnalités principales fonctionnent, bien que légèrement plus compliquées à installer que sous Linux. Voici les premières étapes :

* Installer [python pour Windows](https://www.python.org/downloads/windows/)
* Installer [git pour Windows](https://git-scm.com/download/win)
* Installer [pygame pour Windows](http://pygame.org/download.shtml), la dernière version pour Python 2.7 convient très bien
Ensuite ouvrir le "_git bash prompt_" à partir de son icône dans le menu Windows. Ceci ouvre un terminal compatible avec un grand nombre d'outils Linux.

Tapez la commande suivante dans ce terminal :

* `pip install ipython` (Appuyer sur ENTRER pour valider la commande)

Vous pouvez ensuite sauter à l'étape 2, toujours à partir de ce terminal, en sachant que :

* Si des erreurs surviennent en clônant les dépôts (`git clone`), éliminez le suffixe `.git` dans l'URL et ressayez
* Toujours éliminer le mot clé `sudo` au début des commandes, outil qui n'existe pas sous Windows

## 1.2 Sous Linux
The only officially tested Linux platforms are: Ubuntu 14.04 x64, Ubuntu 16.04, Linux Mint x64, Raspbian Jessie but installation should go well for all other Linux platforms.

D'abord installer les dépendances :
```
sudo apt-get install git python2.7 python-setuptools ipython-notebook python-pygame python-numpy python-xlib python-bottle python-opencv python-pyaudio libportaudio-dev python-dev
```

# 2. Installer le SDK et les applications
Télécharger le logiciel Arbalet avec les lignes de commandes suivantes :
```
~ $ mkdir Arbalet && cd Arbalet
~/Arbalet $ git clone --recursive https://github.com/fablab127/arbasdk.git
~/Arbalet $ git clone https://github.com/fablab127/arbadoc.git
```
Ensuite installer le SDK Arbalet (Software Development Kit) :
```
~/Arbalet $ cd arbasdk
~/Arbalet/arbasdk $ sudo python setup.py install # You will be asked for your password to install these packages)
```
Les applications Arbalet (naimations, jeux, ...) peuvent également être installées, pour ce faire :
```
~/Arbalet $ cd arbapps
~/Arbalet/arbapps $ sudo python setup.py install # You will be asked for your password to install these packages)
```

## Lancer une application
### Forme générale
Once your SDK is installed, running a game or a light animation consists into typing a Python command on the form:
```
python -m arbalet.apps.some.application --some-parameter=42 --hardware --no-gui
```
In short:
* `arbalet.apps.some.application` is the hierarchical module path of the app
* Depending on the app, it may accept different optional or compulsory parameters, adding `--help` as paraamter will describe you the specific parameters of this app
* Optional parameter `--no-gui` (same as `-ng`) tells Arbalet you don't want a simulation window to pop up
* Optional parameter `--hardware` (same as `-w`) tells Arbalet you want to connect to the real hardware (requires that you have built and connected it!) using the technique described in the configuration file

### Concrete Examples to run applications and games
From any directory, try typing the following examples in a terminal and eventually provide some arguments to run applications and games:
* `python -m arbalet.apps.colors` with no argument will execute a swipe color animation in simulation only
* This app accepts a `-t` argument to specific the type of animation, try for instance `python -m arbalet.apps.colors -t flashes`
* `python -m arbalet.apps.colors -t gender -w -ng` will display the app with another type called `gender` to the table with no simulation view (will fail in loop if no hardware is connected)
* To get the list of accepted arguments you can tweak, add `-h` to any app: `python -m arbalet.apps.colors -h`
* Play Tetris in simulation: `python -m arbalet.apps.tetris`
* Play Snake in simulation: `python -m arbalet.apps.snake`
* Visualize an AI playing Snake in simulation: `python -m arbalet.apps.snake.ai`
* Start playing a song in your favorite music player, and enjoy it on the table with the musical spectrum analyser:
`python -m arbalet.apps.spectrum`
* Wanna play to *Guitar Hero* on your Arbalet table? Play to *Lights Hero*, hold your keyboard as a guitar and press keys F1 to F5 when notes are coming to the bumps (based on [*Frets on fire*](http://en.wikipedia.org/wiki/Frets_on_Fire):
`python -m arbalet.apps.lightshero`

All individual applications are located into `arbalet.apps`, other binaries are present though in `arbalet.tools`, such as the application sequencer that runs all apps in a loop (sort of a demo mode):
* Open the demo mode as is: `python -m arbalet.tools.sequencer`. Press joystick button `back` to change app or `start` to reset the game
* Open the [snap server](https://github.com/arbalet-project/arbadoc/wiki/Meta-applications#arbasnap) for visual programming: `python -m arbalet.tools.snap` 

### Arguments
Arbalet apps can be passed arguments, specific to this app or common to all apps. The latest are:
* `--hardware` or `-w`: This will cause the SDK trying to connect to the physical table. Pass this argument if your laptop is  directly connected to the table via USB.
* `--no_gui` or `-ng`: By default a simulated view of the table displays on screen, whether you are connected to the physical table or not. If you do not want such simulation, pass this argument. This is useful to save CPU time or when running headless.

The following are common to all apps but less often used:
* `--config` or `-c`: If you have built a custom table you need to tell the SDK how your table geometry is with a config file. Give a file name to this argument if you do not want to use the default 150 pixels table.
* `--brightness` or `-b`: Attenuate the table brightness. In the dark full brightness (`-b 1.0`) may be aggressive for our poor eyes, pass a float like `-b 0.15` to decrease luminosity. This may crenelate the colors and produce visible defaults. 
* `--server` or `-s`: This argument allow to stream the display over the network to an `Arbaserver` instance running on another laptop that is itself connected to the table. Example: A Raspberry Pi running the `Arbaserver` app is connected to the table and to your network switch. Several clients can connect to the RPi using its IP address `--server 192.168.0.11` to share the table. `Arbaserver` is yet experimental, currently several clients will end up to bad results.
* `--factor_sim` or `-f`: This argument specify the size of the simulated table. This is the size of a side of a single pixel. Default = 30.

For applications needing an input file (input video, song, text file, and so on), it is generally good to use the `--input` and `-i` flags. 

## Now I want to create my app...
To get familiar to the SDK, start by following the 3 basic tutorials. The tutorials are [interactive python notebooks](http://ipython.org/notebook.html) you could follow them online with the links below and copy/paste cells into an ipython session but you should instead go to the `arbadoc` repo that you have cloned and start a notebook session from there. In short:
```
~ $ cd Arbalet/arbadoc/notebooks/en
~/Arbalet/arbadoc/notebooks/en $ ipython notebook
# Your browser should automatically open, click on the first tutorial
```
We start by using Arbalet in an interactive ipython session that helps to understand all these classes presented here above, only after we package our app into a `Application` class.

* [1. Getting started](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/1.getting_started.ipynb)
* [2. Pixels, size and colors](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/2.pixels_size_and_colors.ipynb)
* [3. Create an Arbapp](https://github.com/arbalet-project/arbadoc/blob/master/notebooks/en/3.create_an_arbapp.ipynb)
