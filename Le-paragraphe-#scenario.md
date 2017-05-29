________________
# Le paragraphe #scenario
________________
  - [Les verbes du paragraphe `#scenario`](#les-verbes-du-paragraphe-scenario)
    - [**name** - nomme le scénario](#name---nomme-le-scénario)
    - [**background** - fond de la zone de jeu](#background---fond-de-la-zone-de-jeu)
    - [**screenWidth** - largeur de la zone de jeu](#screenwidth---largeur-de-la-zone-de-jeu)
    - [**screenHeight** - hauteur de la zone de jeu](#screenheight---hauteur-de-la-zone-de-jeu)
    - [**mapWidth** - largeur de la map de jeu](#mapwidth---largeur-de-la-map-de-jeu)
    - [**mapHeight** - hauteur de la zone de jeu](#mapheight---hauteur-de-la-zone-de-jeu)
    - [**mapOrigin** - cellule origine de la map](#maporigin---cellule-origine-de-la-map)
    - [**spriteSize** - dimension d'un sprite](#spritesize---dimension-dun-sprite)
    - [**thick** - unité de temps](#thick---unité-de-temps)
    - [**unit** - nombre de pixel à chaque déplacement d'un sprite](#unit---nombre-de-pixel-%C3%A0-chaque-d%C3%A9placement-dun-sprite)
    - [**showFps** - affichage du nombre d'images par secondes](#showfps---affichage-du-nombre-dimages-par-seconde)
    - [**unactiveOnColid** - désactivation de la détection de collision](#unactiveoncolid---d%C3%A9sactivation-de-la-d%C3%A9tection-de-collision)

## Caractéristiques du paragraphe #scenario

  Déclaration commune à tout le scénario, ce paragraphe obligatoire fourni au moteur les informations indispensables à l'initialisation du contexte d'exécution. Chaque verbe a son importance. Si un verbe est absent, alors une valeur par défaut est prise pour tout le scénario. 

## Les verbes du paragraphe #scenario
________________

### **name** - nomme le scénario

- `name(nom)`  

  Nomme le scénario.

### **background** - fond de la zone de jeu

- `background(#nom)`

  Défini une image qui va servir de fond à la zone de jeu.

  Note : cette instruction n'est pas encore implantée.

### **screenWidth** - largeur de la zone de jeu

- `screenWidth(largeur)`

  Donne la largeur de la zone de jeu. La dimension réelle sera cette largeur multiplié par la dimension donnée par le verbe `spriteSize`.

  En l'absence de cette instruction, la largeur par défaut est de 16.

### **screenHeight** - hauteur de la zone de jeu

- `screenHeight(hauteur)`

  Donne la hauteur de la zone de jeu. La dimension réelle sera cette hauteur multipliée par la dimension donnée par le verbe `spriteSize`.

  En l'absence de cette instruction, la hauteur par défaut est de 16.

### **mapWidth** - largeur de la map de jeu

- `mapWidth(largeur)`

  Donne la largeur de la map de jeu. Cette dimension est exprimée en nombre de sprites.

  En l'absence de cette instruction, la largeur par défaut de la map est de 16.

### **mapHeight** - hauteur de la zone de jeu

- `mapHeight(hauteur)`

  Donne la hauteur de la map de jeu. Cette dimension est exprimée en nombre de sprites.

  En l'absence de cette instruction, la hauteur par défaut de la map est de 16

### **mapOrigin** - cellule origine de la map

- `mapOrigin(col,row)`

  Fixe la cellule de la map servant de point d'origine.

  Note : cette instruction est implantée mais n'a pour l'instant pas d'utilité. Elle est prévue pour de future capacité comme la rotation de la map...

  En l'absence de cette instruction, colonne et ligne d'origine par défaut sont de 0.

### **spriteSize** - dimension d'un sprite

- `spriteSize(dimension)`

  Donne la dimension du coté en pixel d'une unité.

  En l'absence de cette instruction, la dimension par défaut est de 16.

### **thick** - unité de temps

  La définition de cette instruction devrait être : Fixe la durée optimale d'un cycle d'exécution des scripts exprimée en millisecondes. Mais cette fonctionnalité n'est pas implantée et ne le sera peut-être jamais !

  > Ce qu'il faut retenir sur la mesure du temps dans RetroJs est que le moteur vise une cadence de 60 cycles par secondes (dans la mesure où l'instruction requestAnimationFrame du navigateur dans lequel on exécute RetroJS est réglé sur cette fréquence). Si lors du développement on active l'affichage du nombre d'image par seconde avec l'instruction `showFps` dans le paragraphe #scenario, on pourra voir la vitesse réelle. Si elle est inférieure à 60fps après quelques secondes d'exécution alors on pourra conclure que l'équilibre entre la complexité du scénario, les performances du moteur RetroJS et du navigateur et la puissance de la machine n'est pas optimal. 

  En l'absence de cette instruction, le thick par défaut est de 20.

### **unit** - nombre de pixel à chaque déplacement d'un sprite

- `unit(nombre_de_pixels)`

  Quand un sprite se déplace en utilisant l'une des instructions `left`, `right`, `up`, `down`, `goLeft`, `goRight`, `goUp` ou `goDown` son déplacement en pixel est égal au produit de unit par la vitesse du sprite. Cette vitesse est de 1 par défaut et peut-être est modifiée dans le script du sprite par l'instruction `speed`.

  En l'absence de cette instruction, le unit par défaut est de 2.

### **showFps** - Affichage du nombre d'images par seconde

- `showFps`

  Provoque l'affichage du nombre d'image par seconde sous la map pour permettre de juger de la performance du scenario lors de la phase de développement. Pour obtenir une valeur correcte pendant l'utilisation du moteur, l'utilisateur devra rester au minimum 5 secondes sur la page du navigateur (temps utilisé pour calculer un fps moyen).

  En l'absence de cette instruction, l'affichage du nombre d'image n'est pas réalisé.

### **unactiveOnColid** - désactivation de la détection de collision

- `unactiveOnColid`

  Désactive la détection des collisions du moteur RetroJS. Peut-être utilisée lors de la phase de développement mais également dans la version finalisée d'un scénario quand aucun script n'utilise cette capacité ; permet dans ce dernier cas d'améliorer les performances du moteur.

  En l'absence de cette instruction, la détection des collision est activée par défaut.