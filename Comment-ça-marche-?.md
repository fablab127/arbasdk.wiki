# Comment ça marche ?
## Câblage matériel
Le mur Arbalet est composé de 300 modules lumineux chainés, c'est à dire tous branchés bout-à-bout un peu comme une guirlande de Noël. 

![Chaîne de modules WS2801](https://cdn-shop.adafruit.com/970x728/683-01.jpg)

![un seul module WS2801](https://cdn-shop.adafruit.com/970x728/683-02.jpg)

Cependant, et en différence d'une guirlande, ces modules qui possèdent 4 diodes lumineuses chacun sont "intelligents", ils sont en effet capables de se transférer des messages les uns entre les autres. Les câbles entre chaque module comportent 4 fils :

 - 2 fils pour l'alimentation électrique : le + et le - pour transférer l'énergie
 - 2 fils de communication : pour transférer les messages

En langage électronique on appelle un _bus de données_ la chaîne de 2 fils de communication entre tous les modules. Sur un bus de données circulent des messages. Bien que ce ne soit pas le cas de tous les bus, celui mis en oeuvre avec les LEDs d'Arbalet 127 nécessite que chaque message reçu par un module soit d'abord reçu puis envoyé au module suivant, qui lui-même l'envoie au suivant, etc jusqu'au dernier.

Un message, dans notre cas, c'est la couleur que doit afficher chaque module lumineux. La très haute vitesse à laquelle les messages sont reçus puis lus, plusieurs dizaines de millions par seconde, fait que tous les modules ne reçoivent pas le message en même temps et donc que les couleurs d'une module se mettent à jour avec un retard très petit par rapport au module précédent, ce qui ne peux même pas être perçu par l'oeil humain. Mais en multipliant le nombre de modules pour atteindre quelques milliers le retard commencerait à être perceptible voire gênant.

Cependant quand on joue à Tetris, à un instant donné les pixels n'affichent pas tous la même couleur alors qu'ils reçoivent le même message, alors comment ça marche ? Chaque module est en fait numéroté depuis 0 jusqu'à 299 (le numéro 0 étant compris, ça fait bien 300 modules au total), on dit qu'ils sont _adressables_ et chaque numéro est donc une _adresse_. Le message qui est transmis comprend donc l'adresse de chaque pixel et sa couleur correspondante, ainsi chaque pixel peut afficher une couleur différente à un même instant.

Notre chaine de modules comprend donc deux extrémités : une entrée d'où les messages arrivent, et une sortie d'où les messages repartent. Rien n'est branché sur l'extrémité de sortie car il s'agit du dernier pixel, mais de l'autre côté il y a un microcontrôleur.

## Le microcontrôleur Arduino
Un **microcontrôleur** est un petit appareil électronique programmable avec des broches pour brancher d'autres composants éléectronique, comme notre chaîne de LEDs par exemple. A la différence d'un ordinateur, un microcontrôleur a une partie logicielle réduite au **strict minimum** : il ne peut faire tourner qu'**un seul programme** alors qu'un ordinateur possède un système d'exploitation (Windows, Linux ou MacOS par exemple) qui permet justement de faire tourner plusieurs centaines de programmes.

L'avantage c'est qu'à l'allumage le microcontrôleur démarre son programme instantanément, et puisqu'il ne fait qu'une seul chose à la fois, il n'est pas retardé par les autres programme et peut donc aller vite, bien plus vite que si le même programme fonctionnait sur un ordinateur avec Windows par exemple.

Il existe des tas de microcontrôleurs, le nôtre est un Arduino, qui est très populaire chez les makers dans la mesure où il est simplifié, protégé et documenté pour être utilisé par le grand public. Votre cafetière ou votre machine à laver ont elles-aussi un microcontrôleur qui exécute un seul programme correspondant à leur unique fonction : faire le café ou laver le linge.

Par contre, le microcontrôleur ne permet pas de brancher d'écran, ni de clavier ou de souris, pour le programmer on passe par un ordinateur. Ca tombe bien, il y en a un sur l'étagère d'Arbalet 127 !

## L'ordinateur de pilotage
Cet ordinateur, c'est lui qui sait quelle couleur il faut donner à chaque pixel, en fonction du jeu qui est en train de tourner. Le microcontrôleur lui, ne fait que transmettre le signal aux LEDs, rien de plus. L'intelligence est dans l'ordinateur, c'est lui qui compte les points, qui passe au jeu suivant quand vous en avez marre ou qui guide le Snake quand il est en mode automatique.

Le microcontrôleur pourrait en vérité faire fonctionner tous les jeux et animations seul, sans ordinateur, même s'il est moins puissant. La présence de l'ordinateur c'est simplement un choix de conception lié à la dimension pédagogique d'Arbalet. La contrepartie est qu'Arbalet 127 ne peut pas fonctionner si aucun ordinateur n'est branché. 

L'ordinateur d'Arbalet possède une variante de Linux nommée Xubuntu. A la différence de Windows ou MacOS qui désigne un seul système d'exploitation, Linux est une famille complète, et comporte de nombreuses variantes chacune avec leurs points forts et leurs points faibles, les rendant mieux adaptés à certains usages et moins à d'autres. Une variante de Linux est nommée une _distribution Linux_. La nôtre s'appelle Xubuntu.

Sur cet ordinateur, le logiciel de pilotage d'Arbalet a été installé et les icônes se trouvent sur le bureau. [Les explications du logiciel se trouvent ici](https://github.com/fablab127/arbasdk/wiki/Le-logiciel-Arbalet).

