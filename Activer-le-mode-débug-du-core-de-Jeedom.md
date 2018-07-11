## Prérequis ##
Une dépendance est à installer avec composer, voici la ligne de commande :

```
composer require "symfony/debug"
```

Pour activer le mode débug, il faut modifier l'entrée `developer::mode` à `1` dans le fichier `default.config.ini`.
## Comment bénéficier de l'affichage des erreurs en développement ##
Les 3 clés du fichier .ini doivent être modifiées comme ceci :
```ini
;Developer mode
developer::mode = 1
developer::errorhandler = 1
developer::exceptionhandler = 1
```
En cas d'exception, un affichage en clair vous dira où a été trouvée l'erreur.

![Error handler](https://www.nextdom.org/wp-content/uploads/2018/07/Screenshot_2018-07-11-Screenshot.png)