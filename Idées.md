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

