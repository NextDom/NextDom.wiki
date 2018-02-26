Vous trouverez ici une liste des choses impérative à vérifier / modifier dans vos plugins apres les avoir transferés sous le Github de la Team.

Normalement à la création / migration de votre plugin, une série d'issues (**STXX**) sera assigné au plugin reprenant les éléments de cette liste.

## Présentations
* **ST01** : Avoir fait sa propre [présentation](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/02---Pr%C3%A9sentation-des-membres-de-la-Team) en respectant la trame proposée.
* **ST02** : Avoir présenté son [plugin](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/03-Liste-Plugins-&-Roadmap) en respectant la trame proposée.

## Transfert
* **ST03** : Avoir transféré son plugin à la [Team](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Ajouter-un-plugin-existant-%C3%A0-la-communaut%C3%A9)

## Normes
* **ST04** : Avoir mis le **nom** du plugin à la norme XyyyyXyyyy (minuscule tout attaché avec majuscule à chaque mot) (ex : AndroidRemoteControl, veolia_eau doit devenir VeoliaEau).
* **ST05** : Avoir mis le nom de toutes les **variables** et **fonctions** du plugin à la norme yyyyyXyyyy (minuscule tout attaché avec majuscule au mot sauf le premier) (ex : envoiTemperature ou paramTemperature).
* **ST08** : Passer le repo au standard GitFlow [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Gestion-de-sources---Git-&-Co)
* **ST09** : Passer le repo au standard [PSR-2](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Bonnes-pratiques-pour-les-plugins)

## Template
* Avoir utilisé au maximum le plugin [Template](https://github.com/Jeedom-Plugins-Extra/plugin-template) crée par la Team avec toutes les standardisation nécessaires.
* Avoir suivi les bonnes [pratiques](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Bonnes-pratiques-pour-les-plugins)
* Avoir généré la [documentation](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Documentation-d'un-Plugin)

## Reglages du Repo
* Activer les issues dans les settings de votre repo
* Modifier les [droits](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Ajouter-un-plugin-existant-%C3%A0-la-communaut%C3%A9)
* Utiliser 3 branches en respectant la norme [Git-Flow (cf GitKraken)](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/04-Logiciels%2C-Outils-et-Plugins-indispensables#gitkraken)

## Info
* Modifier l'info.json en respectant les regles de la team disponible dans le wiki

## Images
* **ST06** : 
1. Avoir une icone au format de la Team Voir avec cyrilphoenix71 ou [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/07-Cr%C3%A9ation-d'une-icone-plugin)
2. Avoir nommé cette icone NOMDUPLUGIN_icon.xxx (respecter majuscules/minuscules c'est très important)
3. Avoir rangé l'icone en .png et le .pdn dans /plugin_info
4. Avoir rangé l'icone en .png dans /docs/images
5. Avoir Vérifier / modifier le lien de l'image dans [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/03-Liste-Plugins-&-Roadmap (x2))
6. Icones dans les branches develop ET master dès le début (pour wiki et site)
7. Ajouter l'icone Jeedom-Plugins-Extra.png du plugin template dans votre dossier /docs/images
* Ajouter des scheenshotX.png dans /docs/images et les utilisés dans la doc.

## Doc
* **ST10** : Passer la doc au nouveau standard Jeedom + Team (github pages), [Wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Documentation-d'un-Plugin)
* **ST11** : Creer un Readme.me en utilisant le plugin template de la team

## Divers
* **ST07** : 
1. Mettre à la racine du repo le .editorconfig du plugin template
2. Mettre à la racine du repo le ISSUE_TEMPLATE.md du plugin template