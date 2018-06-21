## Les Idées
Vous avez une _**idée de plugin**_ ? Ajoutez-la ici ...

|[plugin-optimise](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-optimise)|[plugin-lumières](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-lumières)|[plugin-generateur-syntaxique](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-generateur-syntaxique)|[plugin-highcharts](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-highcharts)|[plugin-custom](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-custom)|
|:-:|:-:|:-:|:-:|:-:|
|[plugin-plcopen](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-plcopen)|[plugin-keepalived](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-keepalived)|[Plugin-USBIP](https://github.com/NextDom/NextDom/wiki/05-Id%C3%A9es#plugin-usbip)|[plugin-ZiGate](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-ZiGate)|[plugin-mozilla-IOT](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-mozilla-IOT)|[plugin-SoundLevel](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-SoundLevel)|
|[plugin-Neuronal](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-Neuronal)|[plugin-fbxHid](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-fbxHid)|[plugin-DirecteEnergie](https://github.com/NextDom/NextDom/wiki/04-Idées#plugin-DirecteEnergie)|[plugin-HDMI CEC](https://github.com/NextDom/NextDom/wiki/05-Id%C3%A9es#plugin-hdmicec)|[Plugin-Resultats football](https://github.com/NextDom/NextDom/wiki/05-Id%C3%A9es#plugin-resultats-football)|
|[Plugin-Watchdog](https://github.com/NextDom/NextDom/wiki/05-Id%C3%A9es#plugin-Watchdog)|[Plugin-Assistant scenario](https://github.com/NextDom/NextDom/wiki/05-Id%C3%A9es#plugin-AssistantScenario)  |

# Plugins

## plugin-optimise
**(cyrilphoenix71)**
**En cours de réalisation by Sylvaner
Ce plugin permettrait de choisir une liste d'optimisation de nos jeedom comme :

* désactiver les logs de tous les plugins

* désactiver les logs de tous les scenarios

* configurerait les fichiers raspian comme /boot/config.txt suivant le [wiki](https://github.com/NextDom/NextDom/wiki/Optimiser-votre-Jeedom)

* configuer l'overclock


## plugin-lumières
**(cyrilphoenix71)**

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

## plugin-generateur-syntaxique
**(cyrilphoenix71)**

Plugin pour remplacer mon scenario et le rendre accessible a tous le monde :

![](https://snag.gy/mLPCDr.jpg)

## plugin-highcharts
**(cyrilphoenix71)**

Créer un équipement qui afficherait sur le dashboard ou design un objet courbe (1 ou plusieurs courbes).

## plugin-custom
**(cyrilphoenix71)**

Plugin qui permettrait d'activer une personnalisation avancée d'element Jeedom :

* top menu
* scrollbar
* hightcharts
* polices

Et de choisir le thème de chaque personnalisation comme [ici](https://www.highcharts.com/demo/line-time-series/dark-unica) :
![](https://snag.gy/mu8MT3.jpg)

Possiblité de créer un objet pour un design base sur un thème (comme un highcharts)

## plugin-plcopen
**(Ethal)**

Attention idée ENORME de Ethal

Plugin qui permettrait de programmer en ST ou LD (langage automate) avec les equipements Jeedom.

Via une intégration de [plcopen editor](http://www.openplcproject.com/plcopen-editor) 

![](https://static.wixstatic.com/media/757aea_6fe572822a1f49b589879612c2843583~mv2.png/v1/fill/w_890,h_513,al_c,usm_0.66_1.00_0.01/757aea_6fe572822a1f49b589879612c2843583~mv2.png)

## plugin-keepalived
**(slobberbone)**

Ce plugin permettrait d'avoir une Haute Disponibilité de Jeedom. L'idée étant de :

* utiliser drdb pour la réplication de bloc à cloc des données
* utiliser keepalived pour la gestion des master/slave avec une seule ip pour l'ensemble
* coder l'export automatique des configurations des controleurs (zwave etc ...) 
* [non fonctionnel]ou alors gérer la clé zwave via IP avec une passerelle de ce type : https://www.startech.com/fr/Entree-sortie-industrielle/USB-PS2/Serveur-de-peripheriques-USB-sur-IP-Gigabit-10-100-1000-Mbs-1-port~USB1000IP disponible sur Amazon : https://www.amazon.fr/StarTech-com-Serveur-p%C3%A9riph%C3%A9riques-Gigabit-1000/dp/B004ZMYCRG [/non fonctionnel]
* Utiliser le plugin-USBIP pour permettre un accès via TCP aux controleurs USB.
* DRDB : https://www.foulquier.info/tutoriaux/haute-disponibilite-ha-mise-en-place-de-drbd-et-apache-sur-linux-debian-7

## plugin-USBIP
**(slobberbone)**

Ce plugin serait un complément du plugin plugin-keepalived L'idée étant de :

* permettre d'utiliser un périphérique USB depuis un raspberry pi ou n'importe quelle autre machine sous GNU/Linux
* Installation d'esclave depuis Jeedom via ssh
* https://www.baptiste-donaux.fr/raspberry-pi-gerer-lalimentation-des-ports-usb/
* http://usbip.sourceforge.net/
* http://www.seraphiccorp.com/2014/08/usbip-raspberry-pi-kinect-et-sarah/

## plugin-ZiGate
**(doudz)**

* Librairie python : https://blog.mozilla.org/blog/2018/02/06/announcing-project-things-open-framework-connecting-devices-web/

## plugin-mozilla-IOT
**(slobberbone)**
* https://hacks.mozilla.org/2018/02/how-to-build-your-own-private-smart-home-with-a-raspberry-pi-and-mozillas-things-gateway/
* https://blog.mozilla.org/blog/2018/02/06/announcing-project-things-open-framework-connecting-devices-web/

## plugin-SoundLevel
**(byackee)**
Plugin Jeedom permattant de mesurer le niveau sonore d'une pièce avec un simple microphone.

## plugin-Neuronal
**(mika-nt28)**

Plugin jeedom pour crée des réseau neuronal

## plugin-fbxHid
**(mika-nt28)**

Plugin jeedom pour le contrôle de nos Freebox par le protocole HID

## plugin-DirecteEnergie
**(mika-nt28)**

Plugin jeedom pour envoyé nos auto-relever Directe Energie

## plugin-HDMICEC
**(byackee)**

Plugin jeedom permettant le control des appareils connectés en HDMI (protocol CEC)

## plugin-Resultats football
**(byackee)**

Plugin jeedom permettant de réupérer des infos sur les matchs de foot de vos équipes préférées (utilisation de http://api.football-data.org)
Ajouts de la chaine de diffusion

## plugin-Watchdog
**(cyrilphoenix71)**

Ce plugin permettrait de monitorer tous les equipements de la maison :

* Surveillance de delai entre 2 remontée d'info
* Surveillance etat batterie
* Envoi message si alerte

## plugin-AssistantScenario
**(ouquoi)**

Ce plugin permettrait de créer automatiquement ou à la demande des scenarios en fonctions de l'usage de votre installation. L'idée est de faciliter la création de scénario (Les principaux en tous cas) et de rendre le système accessible au plus grand nombre.

* Ex : Le système a détecter que vous avez quitté votre domicile et vous propose de créer un scenario sur cet événement
* Ex : Le système a détecter que tous les matins vous allumer la TV, il vous propose de créer un scenario dédié 
* ...

