# 1 - Activer travis-ci pour le plugin


# 2 - Creer un  .travis.yml 


# 3 - Configuration du plugin pour tester avec travis-ci
Créer un repertoire ``test``

## Tester le core/class/**plugin**.class.php
### Couper ``core/class/<plugin>.class.php`` pour enlever l'inclusion du core lors des tests
* ``Creer core/class/<plugin>_process.class.php`` avec le contenu de ``core/class/<plugin>.class.php``
* garder uniquement les lignes suivantes dans ``core/class/<plugin>.class.php``
```
require_once dirname(__FILE__) . '/../../../../core/php/core.inc.php';
require_once dirname(__FILE__) . '/<plugin>_process.class.php';
```

