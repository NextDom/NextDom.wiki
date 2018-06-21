# NextDom vous dites ? 🤔 C'est quoi ? C'est qui ? Ça vient d'où ? 

Vous l'aurez sans doute compris on parle de **domotique**, car vous n'êtes pas arrivés ici en demandant à [Google](https://www.google.fr/search?q=chat+grincheux&oq=chat+grincheux&aqs=chrome..69i57j0l5.3832j0j1&sourceid=chrome&ie=UTF-8) ou [Bing](https://www2.bing.com/search?q=chat+grincheux&qs=n&form=QBLH&sp=-1&pq=chat+grincheux&sc=1-14&sk=&cvid=2F580EB1222D4C57AA03C7D734039F3E) une image de chat grincheux. 

## Domotique ? 

Oui vous savez, ce truc qui grâce à l'interconnexion de capteurs, d'actionneurs et d'un cœur d'intelligence artificielle vous permet de piloter, organiser, dialoguer ou encore votre maison.

Dans ce domaine une des références s'appelle **Jeedom** !

## Jeedom ?

<img src="https://www.jeedom.com/site/logo.png" align="left" height="90px">

Jeedom est un logiciel de domotique **open-source** diffusé sous licence libre GPL, dont le code source est disponible sur https://github.com/jeedom, permettant, entre autres grâce à l'adoption d'un modèle basé sur des plugins (à l'image d'applications sur nos téléphones), de communiquer avec tous les capteurs / actionneurs existant sur le marché (ou presque) ou d'ajouter des fonctionnalités à son cœur.

Le logiciel né en 2014 grâce à une poignée de développeurs hébergés dans une entreprise, Jeedom SAS, qui gère le _**site Web**_ (http://www.jeedom.com), _**son forum**_ (https://www.jeedom.com/forum/) et l'espace internet de téléchargement des plugins appelé _**Market**_ (https://www.jeedom.com/market/).

Depuis 2014, le développement de Jeedom (cœur et plugins) est assuré par les développeurs historiques de _**Jeedom SAS**_, rejoins par près de 80 développeurs indépendants. 

La volonté des auteurs initiaux de Jeedom de _ne pas récupérer la propriété des développements faits par les développeurs tiers_ témoigne de l'esprit d'ouverture du projet dès son démarrage et est très à l'origine du **succès très important** de Jeedom.

## Et NextDom dans tout çà ?

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/NextDom/NextDom_Square_AlphaBlackBlue.png" align="left" height="90px">

NextDom est un tout simplement **groupe de développeurs** de plugins tiers pour la solution open-source libre et gratuite (FOSS) Jeedom. 

Né **fin 2017** ce regroupement est organisé autour d'un **dépôt** public [Github](https://github.com/NextDom).

En effet il y a **_1 an_**, l'idée de créer un plugin collaboratif à germée dans la tête de _3 développeurs issus du forum Jeedom_ pour **mutualiser** leurs compétences complémentaires et créer un **plugin innovant** avec visuel en _3D_. 

_**L'idée à alors rapidement donner naissance à un groupe motivé et plein d'idées.**_

_Notre regroupement s'est constituée sur des valeurs de partages et d'échanges :_
- de **connaissances** et de **méthodologies** de construction de plugins.
- de mise en commun de codes source et bibliothèques de code pour le développement des plugins et de ressources informatiques pour leur **validation**.
- de partage des **bonnes pratiques** de développement (_généralisation de tests & recette, utilisation des bonnes pratiques de développement PHP et frameworks, ..._).

_Ces objectifs se déclinent de manière opérationnelle selon les axes suivants :_
- proposer une **entraide** entre les différents développeurs, qu'ils soient novices, confirmés, habitués ou occasionnels.
- essayer de définir un **modèle standard** de plugin avec des **normes**, best-practice, documentations nouvelles générations et autres idées d'accompagnement (_PSR-2, tests unitaires, ..._).
- pouvoir échanger sur un [Chat](https://gitter.im/NextDom/Lobby) vivant pour **discuter** autour de la domotique, **partager** et **s'entraider** sur le développement de plugins pour rendre l'expérience plus **interactive**.
- **publier** de nouveaux plugins au nom du regroupement (_AndroidRemoteControl, Opening, Optimize, ..._).
- proposer une nouvelle **procédure** d'installation et de configuration **optimisée** pour des plateformes matérielles DIY (par ex. Odroid C2 à mémoire Emmc, plus performant que le Raspberry) et une image **Ansible** auto-installable et optimisée pour ces matériels
    
_**L'objectif global de NextDom est de faciliter le développement de plugins par des développeurs tiers non affiliés à Jeedom SAS et en tout humilité essayer d'améliorer et d'uniformiser l'efficacité des plugins que nous développons.**_

## Mais pourquoi ce nom ?

_L'étude de sa sémantique nous en apprend un peu plus :_
- **Next** : traduction simple dans la langue de Shakespeare d'une volonté de passer à l'étape suivante, d'évoluer...
- **Dom** : suffixe évoquant la DOMotique.

=>  **NextDom** évoque donc une envie de faire **évoluer** la domotique (et donc Jeedom) via nos **nobles contributions**. 

## Et Après ? Comment utiliser nos plugins ? D'autres projets ?

L'utilisation des plugins NextDom **nécessite une installation fonctionnelle de Jeedom** et **l'ajout d'un composant** qui va permettre d'ajouter et de gérer en configuration les plugins de **NextDom**.

<img src="https://github.com/NextDom/NextDomDesign/blob/master/Release/Plugins/AlternativeMarketForJeedom/AlternativeMarketForJeedom_icon.png" align="left" height="80px">

Ce composant particulier, _**l'Alternative-Market**_, s'installe dans votre Jeedom selon la procédure décrite sur ce [lien](https://nextdom.github.io/plugin-AlternativeMarketForJeedom/fr_FR/).

_(Attention toutefois, si vous avez fait l'acquisition d'un Service Pack Jeedom, la société Jeedom SAS pourra vous refuser le support des plugins issus de ce regroupement.)_

Les différents plugins gérés par [l'équipe](https://github.com/orgs/NextDom/people) sont accessible [ici](https://github.com/NextDom)

En **parallèle**, l'équipe travaille sur un **refactoring** de certaines parties du logiciel (_le core_) afin de faciliter **l’ouverture** à de nouveaux plugins, d'en **améliorer les performances**, la **lisibilité** pour des développeurs tiers, la **sécurité** et la **maintenabilité**. 

Le résultat de notre travail sera _**publié sous licence libre GPL**_ et sera mis à la disposition de la **communauté**.

L'initiative NextDom est **complémentaire** au modèle économique que souhaite mettre en place Jeedom SAS (_plugins payants, support payant via des tickets, vente de matériel Jeedom Smart, prestations d'installation et de consulting, etc._).

_**Notre approche est de conserver Jeedom dans un modèle libre et gratuit, suivant les fondamentaux de l'open-source et d'offrir une solution totalement maintenue par la communauté.**_

L'association _**NextDom**_ est **ouverte**, venez **discuter** avec nous sur notre [Chat](https://gitter.im/NextDom/Lobby) ou notre [Forum](https://www.nextdom.org/forum).

Vous pouvez aussi poster vos idées d'amélioration ou rapport de bug dans les [issues](https://github.com/NextDom/NextDom/issues). (_Attention à affecter à un projet_).

## Notre identité ? Comment nous repérer ? Où nous retrouver ?

_En cherchant de ces logos :_

<a href="https://nextdom.org"><img src="https://github.com/NextDom/NextDomDesign/blob/master/Release/NextDom/NextDom_Square_AlphaBlackBlue.png" align="left" height="150px">
<img src="https://github.com/NextDom/NextDomDesign/blob/master/Release/NextDom/NextDom_Square_BlueWhite.png" align="center" height="150px">
<img src="https://github.com/NextDom/NextDomDesign/blob/master/Release/NextDom/NextDom_Wide_BlueWhite.png" align="center" height="150px">
<img src="https://github.com/NextDom/NextDomDesign/blob/master/Release/NextDom/NextDom_Wide_AlphaBlackBlue.png" align="right" height="150px">
</a>

_Ou en vous rendant sur notre [Site](https://nextdom.org) et notre [Portail Développeur](https://nextdom.github.io/)_