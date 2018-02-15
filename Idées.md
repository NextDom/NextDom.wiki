# Liste des idées de la team

## Plugins

### plugin-optimise (cyrilphoenix71)

Ce plugin permettrais de choisir une liste d'optimisation de nos jeedom comme :

* désactiver les logs de tous les plugins

* désactiver les logs de tous les scenarios

* configurerait les fichiers raspian comme /boot/config.txt suivant le [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Optimiser-votre-Jeedom)


### plugin-lumières (cyrilphoenix71)

Gestion complexes des lumières de la maison :

* Création de **groupes** (ex: Salon, Cuisine, Salon+Cuisine, 2 ampoules sur 3 de la pièce salon) avec équipements Jeedom en une liste numérotée (voir mode INC, DEC).
NB : Gestion de non spécifique au type éclairage : prise pour lampe de chevet

* Création de **pilotages** en déclarant un déclencheur (équipement ou horaire), un mode ou un équipement seul et un groupe.

* Modes de marche : 
1. ON : allume 
2. OFF : éteint 
3. TOGGLE : inverse l'état 
3. INC : allume un des équipement du groupe a chaque déclenchement
4. DEC : éteint un des équipement du groupe à chaque déclenchement
5. TIMER : allume pendant X sec puis éteint
6. BLINK : clignoteur X fois pour Y sec allumé et Z sec éteint puis reste ou non allumé

![](https://snag.gy/qzJT63.jpg)

### plugin-generateur-syntaxique (cyrilphoenix71)

Plugin pour remplacer mon scenario et le rendre accessible a tous le monde :

![](https://snag.gy/mLPCDr.jpg)

### plugin-highcharts

Créer un équipement qui afficherait sur le dashboard ou design un objet courbe (1 ou plusieurs courbes).


### plugin-custom

Plugin qui permettrait d'activer une personnalisation avancée d'element Jeedom :

* top menu
* scrollbar
* hightcharts
* polices

Et de choisir le thème de chaque personnalisation comme [ici](https://www.highcharts.com/demo/line-time-series/dark-unica) :
![](https://snag.gy/mu8MT3.jpg)

Possiblité de créer un objet pour un design base sur un thème (comme un highcharts)

## plugin-plcopen (Ethal)

Attention idée ENORME de Ethal

Plugin qui permettrait de programmer en ST ou LD (langage automate) avec les equipements Jeedom.

Via une intégration de [plcopen editor](http://www.openplcproject.com/plcopen-editor) 

![](https://static.wixstatic.com/media/757aea_6fe572822a1f49b589879612c2843583~mv2.png/v1/fill/w_890,h_513,al_c,usm_0.66_1.00_0.01/757aea_6fe572822a1f49b589879612c2843583~mv2.png)