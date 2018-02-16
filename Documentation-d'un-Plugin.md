# Arborescence du dossier docs

La documentation d'un plugin doit être dans le repertoire `/docs` du plugin.

Celui-ci est composé, a minima, des sous répertoires et fichiers suivants:

`_layouts` : layout de la documentation (ie entete,marque page,..), gérer par la robot Jeedom ??

`assets`	: contient la font, le css.. de la documentation, gérer par la robot Jeedom ???

`fr_FR`: c'est ici que vous faites votre documentation dans un fichier `index.md` (format markdown) et dans un fichier `changelog.md`, les notes de versions.

`images` : les images, screenshot que vous voulez ajouter à vos fichiers markdown (ie index et changelog)

`404.html` : contient la page de redirection en cas d'erreur, gérer par le robot Jeedom,

`_config.yml` : gérer par le robot Jeedom,

`index.html` : page de redirection,

# Jeedom 

Pour indiquer à Jeedom le chemin de la documentation, il faut insérer dans le fichier `/plugin_info/info.json` les lignes suivantes:  
`"changelog" : "https://jeedom.github.io/plugin-<id du plugin>/#language#/changelog"`  
`"documentation" : "https://jeedom.github.io/plugin-<id du plugin>/#language#/"`

Des repertoires tel que `es_ES`, `en_US`,... seront créer automatiquement lors du passage du robot de traduction.

En conclusion, la documentation est dans le repertoire `/docs/fr_FR` dans des fichiers de type markdown, et vos images pour la documentation dans le répertoire `/docs/images`.

# Création ou modification des docs ves nouveau standard de la team



