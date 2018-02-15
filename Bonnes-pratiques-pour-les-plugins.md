> Le code doit être compatible avec PHP 5.6 pour fonctionner parfaitement avec Jeedom Core
 de Jeedom SAS

## Coding Style Guide

Les plugins doivent respecter [PSR-2](https://www.php-fig.org/psr/psr-2/), ce sont des guidelines communément admises dans le monde PHP. Elles sont une bonne base.
### DANS LES GRANDES LIGNES NOUS POUVONS RETENIR :
L’indentation se fait avec 4 espaces et non des tabulations, de cette manière le rendu est identique sur tous les IDE. Il est possible de configurer son IDE pour que l’appui sur la touche Tab produise 4 espaces.

Les classes sont nommées en StudlyCaps n’est à dire que la première lettre est une majuscule. Il n’y a pas de underscore ou de tiret bas dans le nom.

### Exemple:
```PHP
<?php

namespace Vendor\Package;

class ClassName
{
    public function fooBarBaz($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
```
### Les attributs d'une class
Les attributs sont nommés en camelCase, c'est à dire que la première lettre est en minuscule. Il n’y a pas de underscore ou de tiret bas dans le nom. Si il existe des getter/setter pour ces attributs, les setters doivent renvoyer $this.
 
### Les méthodes d'une class
Les méthodes sont nommés en camelCase, c'est à dire que la première lettre est en minuscule. Il n’y a pas de underscore ou de tiret bas dans le nom. 

Exemple:
```php
<?php

namespace Vendor\Package;

class ClassName
{
    private $foo;
    
    private $barBaz;

    public function setFoo($foo)
    {
        $this->foo = $foo;
        return $this;
    }

}
```

## Fichiers de class PHP
Les fichiers sont nommés comme les classes c’est-à-dire avec la première lettre en majuscule sans .class.php comme extension. Juste .php .

>  D’une manière générale, un fichier PHP ne contiens qu’une seule classe. Il faut créer autant de fichiers que de classes. 
## Fin de fichier php
Si un fichier se termine par du code PHP et ne comporte rien ensuite (pas de html), il ne faut pas mettre de balise fermante PHP ?> . Il y a un risque qu'une entête HTML sont générée pouvant entrainer l’arrêt de l’exécution du code.

## Les test unitaires
Les tests unitaires sont optionnels, cependant si ils existent, ils doivent être créé avec [PhpUnit](https://phpunit.de/) 

Work in progress...
