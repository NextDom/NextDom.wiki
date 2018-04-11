Afin d'offrir des plugins de qualité, chacun doit répondre aux critères suivants

## Nom des plugins
Tous les plugins doivent commencer par une majuscule. Si plusieurs mots se suivent, ils doivent être collés et avoir tous une majuscule.
Le répertoire du plugin commence par **plugin-**
_Exemple : plugin-GoodIdea_

## Documentation
### Le fichier README.md
Situé à la racine du projet, il doit contenir : 
* L'icône d'état du build travis de la branche master
* La couverture du code de la branche master
* L'icône d'état du build travis de la branche develop
* La couverture du code de la branche develop
* L'icône du plugin
* Une courte présentation du plugin
* Une capture d'écran du plugin
* Des liens vers le documentation générale, configuration, FAQ, changelog

### Documentation générale
Elle doit se trouver dans le répertoire docs/fr_FR et présenter plus en détails les fonctionnalités du plugin.

### Configuration
Ce document doit contenir les informations sur les options de configuration du plugin

### Changelog
Ce document doit présenter les évolutions du plugin au court des version

### FAQ
Si nécessaire, ce document doit permettre de répondre aux questions récurrentes des utilisateurs

### index.md
Inclut l'ensemble des fichiers précédents.
Exemple : 
```
{% include_relative presentation.md %}
{% include_relative configuration.md %}
{% include_relative changelog.md %}
````

[Explication détaillé de la documentation d'un plugin](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Documentation-d'un-Plugin)

## Icône du plugin
La création de l'icône doit suivre les indications sur cette [page du Wiki](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/07-Cr%C3%A9ation-d'une-icone-plugin)

## Gestion du code
Le code source doit être présent sur GitHub. Si possible, il doit suivre la norme Git Flow.
Au minimum, chaque projet doit posséder 2 branches.
* develop : Modifications en cours
* master : Release du plugin

## Qualité du code
### Documentation
La documentation du code permet à n'importe qui de comprendre le fonctionnement. Le suivi d'une norme permet aux IDE de rendre visible ces commentaires pour comprendre les paramètres d'une fonction sans avoir à se déplacer dans le fichier correspondant.
En fonction des languages utilisés, ils doivent respecter les normes suivantes : 
* PHP : [PHPDoc](https://github.com/phpDocumentor/fig-standards/blob/master/proposed/phpdoc.md)
```php
/**
 * This is a Summary.
 *
 * @see Markdown
 *
 * @param int        $parameter1 A parameter description.
 * @param \Exception $parameter2 Another parameter description.
 *
 * @\Doctrine\Orm\Mapper\Entity()
 *
 * @return string
 */
function test($parameter1,\Exception $parameter2)
{
}
```
* Python : [PEP-0287](https://www.python.org/dev/peps/pep-0287/) propose [reStructuredText](http://www.sphinx-doc.org/en/stable/domains.html#info-field-lists)
```python
"""
This is a reST style.

:param param1: this is a first param
:param param2: this is a second param
:returns: this is a description of what is returned
:raises keyError: raises an exception
"""
```
* Javascript : [JSDoc](https://github.com/shri/JSDoc-Style-Guide)
```php
/**
 * Takes 2 numbers and returns their sum.
 * @param   {number} a the first number
 * @param   {number} b the second number
 *
 * @returns {number} the sum of a and b
 */
function addNumbers(a, b) {
  return a + b;
}
```

## Tests du code
Travis sera utilisé pour la vérification automatique du code.
Chaque plugin devra au minimum couvrir les parties critiques de son code avec des tests unitaires.
[Documentation pour l'implémentation de Travis](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/Tester-un-plugin-avec-travis-ci)