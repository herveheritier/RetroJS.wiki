Welcome to the RetroJS wiki!

_____________
# RetroJS
_____________

## TODO
documenter : 

reset, getRegisterVar, ifEqualGoto, ifInfGoto, ifSupGoto, create, rotate, setRotation, setDxyOnAngle, move ( / _rend la main_), ifEqualGosub, ifInfGosub, ifSupGosub, followPath ( / _rend la main_), dequeue, enqueue, countNamed, printCenter, print, charMap, launchScenario, say, setDy, setDx, setRandomVar, 

________________

- [Présentation de RetroJS](#présentation-de-retrojs)
  - [**RetroJS c'est quoi ?**](#retrojs-cest-quoi-)
  - [**Le moteur RetroJS**](#le-moteur-retrojs)
  - [**Le pseudoCode**](#le-pseudocode)
  - [**Le scenario**](#le-scenario)
  - [**Les balises de paragraphe**](#les-balises-de-paragraphe)
  - [**Rendu**](#rendu)
- [Le paragraphe #scenario](https://github.com/herveheritier/RetroJS/wiki/Le-paragraphe-%23scenario)
- [Les paragraphes #script](https://github.com/herveheritier/RetroJS/wiki/Les-paragraphes-%23script)

________________
## Présentation de RetroJS
________________
### **RetroJS c'est quoi ?**
  
  Avant de répondre à cette simple(!) question, commençons déjà par dire ce que n'est pas RetroJS. 

  - RetroJS n'est pas un framework
  
    Il ne peut pas être intégré dans un environnement logiciel pour réaliser des tâches spécialisées.

  - RetroJS n'est pas un langage

    Il ne peut être utilisé pour développer un logiciel.

  C'est quoi alors ?

  - **RetroJS** est un **moteur de jeu**

    C'est un moteur un peu particulier. Son coeur est très léger (~100ko non minify). Il a été développé en javascript pour fonctionner dans les navigateurs supportant le HTML5. Le moteur a pour seule fonction d'interpréter un jeu d'instructions spécifiques que l'on nomme "RetroJS pseudoCode". 

### **Le moteur RetroJS**

  Le moteur joue un rôle de chef d'orchestre où chaque membre de l'orchestre est un sprite.

  Chaque sprite possède un script qui est une suite d'instruction en pseudoCode.

  Le moteur fonctionne par cycles. Chaque cycle va réaliser un ensemble d'opérations puis quand le cycle s'achèvera, le moteur va démarrer un nouveau cycle qui va réaliser le même ensemble d'opérations que le cycle précédent.

  Un cycle se décompose en une série d'opérations réalisées dans un ordre précis :
  - calcul des collisions
  - exécution des instructions courantes du script de chaque sprite
  - suppression des sprites morts
  - rafraichissement de l'affichage

  La tâche la plus complexe est l'exécution de chaque script de chaque sprite.
  
  Dans un cycle et pour chaque sprite, les instructions de son script sont exécutées à partir de celle qui suit la dernière instruction a avoir été exécutée durant le cycle précédent et jusqu'à la prochaine instruction qui rendra la main au moteur pour traiter le script du sprite suivant.

  Le développeur devra savoir différencier les instructions capable de rendre la main au moteur, parce qu'en l'absence de celle-ci à l'intérieur d'une boucle fonctionnelle, la main ne sera jamais rendue au moteur !

### **Le pseudoCode**

  Le pseudoCode est un ensemble de verbes servant à composer les scripts. C'est une grammaire simple où chaque verbe est une instruction avec ou sans paramètres. Chaque instruction est indépendante. A l'exécution, une instruction réalisera des opérations plus ou moins complexes qui modifieront l'état du sprite associé au script dans laquelle elle se trouve. Les paramètres d'une instruction quand celle-ci en possède, sont des valeurs, des variables ou des étiquettes. 

### **Le scenario**

  Le scénario est un fichier texte contenant le pseudoCode. C'est la matière première à fournir au moteur RetroJS. On peut l'assimiler à une application ou un niveau d'un jeu. Il rassemble l'ensemble des déclarations et des scripts. Il est organisé en paragraphes. Chaque paragraphe est identifié par une balise commençant par le caractère `#`.

### **Les balises de paragraphe**

  Les balises sont ici présentées succintement, un chapitre plus détaillé étant réservé plus loin pour chacune d'elle.
  
  - `#scenario`

    Déclaration communes à tout le scénario.

    Ce paragraphe est obligatoire.

    *Les verbes réservés : name, background, screenWidth, screenHeight, mapWidth, mapHeight, mapOrigin, spriteSize, thick, unit, showFps, unactiveOnColid*

  - `#resources` 

    Déclaration des ressources externes permettant de faire correspondre chaque ressource déclarée à un nom d'usage pour en faciliter l'utilisation dans les scripts.

    Ce paragraphe est optionnel et un seul peut-être présent.

    *Les verbes réservés : audio, img*

  - `#map`

    Déclaration de la map représentant le terrain ou l'aire de jeu dans laquelle se déroule le scénario.

    Ce paragraphe est optionnel et un seul peut-être présent.

    *Pas de verbes mais un formalisme spécifique pour décrire une zone rectangulaire décrivant la surface de jeu où chaque emplacement est soit une case vide, soit un sprite.*

  - `#pathes`

    Déclaration de chemin pour le déplacement de sprites. Permet d'intégrer dans le scénario des trajets que l'on pourra faire parcourir par des sprites. Facilite la scénarisation des déplacements d'un ou plusieurs sprites, comme par exemple les vaisseaux aliens dans un shoot'em up spatiale comme le jeu Galaga de Namco.

    Ce paragraphe est optionnel et un seul peut-être présent.

  - `#generateFromMap`

    Déclaration nécessaire pour que le moteur génère la map. 

    *Un verbe réservé : path*

     Ce paragraphe est optionnel et un seul peut-être présent. Si il est présent, le paragraphe `#map` doit aussi être présent.
      
  - `#script(nom)`

    Ce paragraphe sert à la déclaration d'un script. Il est identifié par son paramètre nom dont la valeur est libre et unique (deux scripts ne doivent pas avoir le même nom).

    Il contient une série d'instructions qui vont piloter le fonctionnement de chaque sprite auquel il est associé dans un paragraphe `#element`.

    Il peut y avoir plusieurs paragraphes `#script`.

    *Plus de 120 verbes réservés.*

  - `#element(caractere|nom)`

    Ce paragraphe sert à la déclaration d'un élément, il est soit associé à un caractère utilisé dans la map, soit nommé. Ce paramètre est libre et unique (deux éléments ne doivent avoir la même valeur de paramètre).

    Dans ce paragraphe on trouvera toujours une instruction `script(nom)` permettant de mettre en place une association entre un script et les sprites que cet élément va permettre de générer.

    Il peut y avoir plusieurs paragraphes `#element`.

     *Les verbes réservés : setVar, script*

  - `#generateElement(nom[,nombre[,listeDeConstantes]])`

    Ce paragraphe qui doit rester vide, sert à la génération de sprites. La génération fait appel à la déclaration faite dans le paragraphe `#element(nom)` correspondant. Il permet de faire générer autant de sprites que précisé par le paramètre `nombre` (optionnel). Et si une liste de `listeDeConstantes` est fournie en paramètre, chaque sprite créé se verra attribuer les constantes définies dans cette liste.

    La `listeDeConstantes` est de la forme  
`constante:valeur[;constante:valeur][/constante:valeur[;constante:valeur]]`  
Exemple : [Page](http://heritier.herve.free.fr/RetroJS/docsamples/herbes.html) / [Scenario](http://heritier.herve.free.fr/RetroJS/docsamples/resources/herbes.txt) / [Ressources](http://heritier.herve.free.fr/RetroJS/docsamples/resources/herbes.png)

    Il peut y avoir plusieurs paragraphes `#generateElement`.

  - `#generateFromMap`

    Ce paragraphe qui doit rester vide, sert à la génération de sprites à partir de la map.

    Il ne doit y avoir qu'un seul paragraphe `#generateFromMap` et celui-ci n'est autorisé que si le paragraphe `#map` existe.

### **Rendu**

Le rendu utilise les capacités 2D de la balise canvas HTML5 et la librairie WebGL Pixi.js

Le source du moteur est construit pour faciliter une migration vers d'autres librairies ou d'autres techniques de rendu. On pourrait par exemple envisager d'utiliser le rendu css sans avoir à faire une réécriture complète du moteur...