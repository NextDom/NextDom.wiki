> Le code doit être compatible avec **PHP 5.6** pour fonctionner parfaitement avec Jeedom Core
 de Jeedom SAS

## Gestionnaire de version

Suivre les bonnes pratiques d'utilisation des outils liés à [Github, git & Co](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Gestion-de-sources---Git-&-Co)

## License & Copyright
Penser à ajouter/modifier les entêtes de tous vos fichiers avec : 
```
/*
 * This file is part of the NextDom software (https://github.com/NextDom or http://nextdom.github.io).
 * Copyright (c) 2018 NextDom -- [VOTRE_PSEUDO_OU_NOM].
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, version 2.
 *
 * This program is distributed in the hope that it will be useful, but
 * WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
 * General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program. If not, see <http://www.gnu.org/licenses/>.
 */
```


## Coding Style Guide

Les plugins doivent respecter [PSR-2](https://www.php-fig.org/psr/psr-2/), ce sont des guidelines communément admises dans le monde PHP. Elles sont une bonne base.
### DANS LES GRANDES LIGNES NOUS POUVONS RETENIR :
L’indentation se fait avec **4 espaces** et non des tabulations, de cette manière le rendu est identique sur tous les IDE. Il est possible de configurer son IDE pour que l’appui sur la touche Tab produise 4 espaces.

Les classes sont nommées en **StudlyCaps** n’est à dire que la première lettre est une majuscule. Il n’y a pas de underscore ou de tiret bas dans le nom.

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
Les attributs sont nommés en **camelCase**, c'est à dire que la première lettre est en minuscule. Il n’y a pas de underscore ou de tiret bas dans le nom. Si il existe des getter/setter pour ces attributs, les setters doivent renvoyer $this. **Renvoyer $this** permet de chainer les setters.
### Exemple :
```php
<?php

$foo->setBar('plouf')->setBaz(1);

```
 
### Les méthodes d'une class
Les méthodes sont nommés en **camelCase**, c'est à dire que la première lettre est en minuscule. Il n’y a pas de underscore ou de tiret bas dans le nom. 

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
## Usage des namespaces
Actuellement (01/2018), seul le **namespace global** (le slash \) est utilisé par je projet Jeedom. Comme le but est aussi de se préparer pour l'avenir, chaque fois qu'une classe native de PHP est utilisé, il faut précéder son nom de \ .
### Exemple :
```php
<?php

$data =  new \DateTime();
```
## Les comparaisons à null ou à un booléen
Toutes les comparaisons à null ou à un booléen **doivent** être comparées strictement. La comparaison stricte optimise l'exécution du code.
> Avec les booléens et null, seule la comparaison stricte (avec === ) devrait être utilisée pour réduire les risques de bugs et améliorer les performances.

## Gestion des chaines de caractères en UTF-8

Les opérations basiques sur les chaînes de caractères comme la concaténation ou l’affectation de chaînes à des variables ne demandent rien de particulier en ce qui concerne l’UTF-8. En revanche, la plupart des fonctions manipulant les chaînes comme strpos() et strlen() ont besoin d’une attention particulière. Ces fonctions ont en effet souvent leur contre-partie mb_ comme mb_strpos() et mbstrlen(). Ces fonctions mb proviennent de l’extension pour les chaînes de caractères multi-octets et ont été conçus spécialement pour les chaînes Unicode.

Vous devez utiliser les fonctions mb_* à chaque fois que vous manipulez une chaîne de caractère Unicode. Par exemple, si vous utilisez substr() sur une chaîne UTF-8, il y a de forte chance pour que le résultat contienne des caractères à moitié tronqués. La fonction correcte dans ce genre de cas serait d’utiliser mb_substr().
## Fichiers de class PHP
Les fichiers sont nommés comme les classes c’est-à-dire avec la première lettre en majuscule avec .class.php comme extension*. 

>  D’une manière générale, un fichier PHP ne contiens qu’une seule classe. Il faut créer autant de fichiers que de classes. C'est un principe de séparation des responsabilités.
# **/!\ Fin de fichier php**
Si un fichier se termine par du code PHP et ne comporte rien ensuite (pas de HTML), il ne faut pas mettre de balise fermante PHP ?> . [Il y a un risque qu'une entête HTML sont générée pouvant entrainer l’arrêt de l’exécution du code.](http://php.net/manual/fr/language.basic-syntax.phptags.php).

# Mauvaises pratiques

Est considéré comme une mauvaise pratique fréquemment observée, l'affectation dans une condition.
### Exemple de ce qu'il ne faut pas faire
```php
<?php

if ($line = $file->getLine()) {
    // some one
}
```
# La sécurité
Même si c'est évident, il est toujours bon de rappeler qu'il ne faut pas accéder aux superglobales ($_POST, $_GET, $_PUT, ...) directement. C'est d'autant plus vrai, si vous affichez la chaine de caractères récupérée sans traitements.
La façon la plus simple est d'utiliser la fonction htmlspecialchar().

### Exemple
```php
<?php

if( isset($_GET['foo'] && !empty($_GET['foo'])) {
    echo htmlspecialchar($_GET['foo']);
}

```
# Fin de fichier en PHP

### Extrait de la Doc de PHP
> Si un fichier est purement du code PHP, il est préférable de ne pas placer la balise de fermeture à la fin du fichier. Ceci permet d'éviter d'oublier un espace ou une nouvelle ligne après la balise de fermeture de PHP, ce qui causerait des effets non voulus car PHP commencera à afficher la sortie, ce qui n'est souvent pas ce qui est désiré. 

## Les test unitaires
Les tests unitaires sont optionnels, cependant si ils existent, ils doivent être créé avec [PhpUnit](https://phpunit.de/) 

*C'est une entorse au PSR-2 due à la compatibilité avec le Jeedom Core

Work in progress...
