Vous trouverez ici une liste des choses impérative à vérifier / modifier dans vos plugins apres les avoir transferés sous le Github de la Team.

Normalement à la création / migration de votre plugin, une série d'issues (**STXX**) sera assigné au plugin reprenant les éléments de cette liste.

## Globalement 
* Avoir utiliser au maximum le plugin [Template](https://github.com/Jeedom-Plugins-Extra/plugin-template) crée par la Team avec toutes les standardisation nécessaires.

## Présentations
* **ST01** : Avoir fait sa propre [présentation](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/02---Pr%C3%A9sentation-des-membres-de-la-Team) en respectant la trame proposée.
* **ST02** : Avoir présenté son [plugin](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/03-Liste-Plugins-&-Roadmap) en respectant la trame proposée.

## Transfert
* **ST03** : Avoir transféré son plugin à la [Team](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Ajouter-un-plugin-existant-%C3%A0-la-communaut%C3%A9)

## Normes
* **ST05** : Avoir mis le nom de toutes les **variables** et **fonctions** du plugin à la norme yyyyyXyyyy (minuscule tout attaché avec majuscule au mot sauf le premier) (ex : envoiTemperature ou paramTemperature).
* **ST08** : Passer le repo au standard GitFlow [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Gestion-de-sources---Git-&-Co)
* **ST09** : Passer le repo au standard [PSR-2](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Bonnes-pratiques-pour-les-plugins)

En attente de définition de la façon de mettre en oeuvre :
* **ST04** : Avoir mis le **nom** du plugin à la norme XyyyyXyyyy (minuscule tout attaché avec majuscule à chaque mot) (ex : AndroidRemoteControl, veolia_eau doit devenir VeoliaEau).

## Reglages du Repo
* **ST13** : Settings
1. Activer les issues dans les settings de votre repo
2. Modifier les [droits](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Ajouter-un-plugin-existant-%C3%A0-la-communaut%C3%A9)
3. Activer les [pages](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Documentation-d'un-Plugin#activer-les-pages-pour-votre-repo)

## Info
* **ST12** : Modifier l'info.json en respectant les regles de la team disponible dans le wiki

## Images / Design
* **ST06** : Icone
1. Avoir une icone au format de la Team Voir avec cyrilphoenix71 ou [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/07-Cr%C3%A9ation-d'une-icone-plugin)
2. Avoir nommé cette icone NOMDUPLUGIN_icon.xxx (respecter majuscules/minuscules c'est très important)
3. Avoir rangé l'icone en .png et le .pdn dans /plugin_info
4. Avoir rangé l'icone en .png dans /docs/images
5. Avoir Vérifié / modifié le lien de l'image dans [wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/03-Liste-Plugins-&-Roadmap (x2))
6. Icones dans les branches develop ET master dès le début (pour wiki et site)
7. Ajouter l'icone Jeedom-Plugins-Extra.png du plugin template dans votre dossier /docs/images
* **ST14** : Ajouter des scheenshotX.png dans /docs/images et les utilisés dans la doc
* **ST15** : Reprendre le design du plugin template de la team pour les pages config du plugin et config équipements

## Doc
* **ST10** : Passer la doc au nouveau standard Jeedom + Team (github pages), [Wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Documentation-d'un-Plugin)
* **ST11** : Créer un Readme.me en utilisant le plugin template de la team

## Divers
* **ST07** : Configs
1. Mettre à la racine du repo le .editorconfig du plugin template
2. Mettre à la racine du repo le ISSUE_TEMPLATE.md du plugin template

* **ST07** : Chat
Ouvrir une room de chat : Dans Gitter, cliquer en bas sur "ADD A ROOM". Saisir plugin- et choisir celui que l'on souhaite...