# 1 - Activer travis-ci pour le plugin
Dans le github du plugin:
- setting
- integration&services
- add a service
- travis-ci
- laisser les champs blancs sauf `domain`  `notify.travis-ci.org`
- activer le service

# 2 - Activer le service sur travis-ci

Il faut aller à l'adresse suivante et cliquer sur activer travis-ci
https://travis-ci.org/NextDom/plugin-NomDuPlugin

# 3 - Creer un  .travis.yml

Mettre en place un .travis.yml ultra simple pour verifier le fonctionnement de travis-ci et s'assurer qu'il n'y a pas d'erreur de syntaxe avant de lancer les tests. Le fichier doit se trouver à la racine du repertoire du plugin

```yml
language: php
php:
  - 5.6
before_script:
    - find . -type f -name *.php | xargs -n1 php -l
script: 
    - cd ${TRAVIS_BUILD_DIR}/tests
    - pwd
after_success:
    - cd ${TRAVIS_BUILD_DIR}/tests
    - ls -latr
after_failure:
    - cd ${TRAVIS_BUILD_DIR}/tests
    - ls -latr
```
En cas de multiple langage il faut : 
```yml
matrix:
  include:
    - language: php
      php: 5.6
....
    - language: python
      python: 2.7
....
```
Lors de chaque commit un build est lancé sur [https://travis-ci.org/NextDom/](https://travis-ci.org/NextDom/)

Il faut maintenant lancer les tests et donc remplacer le paragraphe `script` par la commande de test ainsi que la commande vérifiant si les tests sont bons. Cette commande doit rendre 0 si tout est ok.

Exemple:
```sh
script
  - cd ${TRAVIS_BUILD_DIR}/tests;./RunVeoliaTests.sh
  - diff -B veolia_sudest_data/testVeoliaSudEst.txt veolia_sudest_data_src/testVeoliaSudEst.txt
```
Si le code retour de la dernière commande vaut 0, `after_success` et `deploy` vont être exécutés

Sinon seulement `after_failure` sera lancé.

Il faut mettre dans `after_failure`les informations nécessaires pour comprendre le problème, l'environnement travis-ci est effacé immédiatement après le build.

Exemple:

```console
after_failure:
    - cd ${TRAVIS_BUILD_DIR}/tests
    - cat veolia_sudest_data/testVeoliaSudEst.txt
    - grep "displayConfig" veolia_sudest_data/testVeoliaSudEst.txt > results.txt
    - grep "displayConfig" veolia_sudest_data_src/testVeoliaSudEst.txt > base.txt
    - diff  base.txt results.txt
```
Il est possible de restreindre le build travis-ci a une liste de branches:
```yml
branches:
  only:
    - master
```
Quand tout se passe bien on peut creer une release sur github
il faut créer une api key sur github et la stocker dans une variable travis-ci `$GH_TOKEN`
```yml
deploy:
     provider: releases #Spécifie la publication sur github release
     api_key:
         secure: $GH_TOKEN
     file:
         - veolia_sudest_data/testVeoliaSudEst.txt # ajoute ce fichier dans la release sur github
     skip_cleanup: true # interdit le cleanup travis-ci avant la publication
     on:
       repo: rjullien/plugin-veolia_eau
       branche: master # Force la branche master, ca ne semble pas marcher pour le code, ca utilise le branche de défaut dans github
```
Il y a un exemple dans le [plugin-template](https://github.com/Jeedom-Plugins-Extra/plugin-template/blob/develop/.travis.yml) avec une verification syntaxique du php, de la documentation et un verification de l'orthographe pour la documentation.

- [Documentation travis-ci buid](https://docs.travis-ci.com/user/customizing-the-build)
- [Documentation travis-ci deployement](https://docs.travis-ci.com/user/deployment)

# 4 - Configuration du plugin pour tester avec travis-ci
Créer un repertoire ``tests`` à la racine du repertoire du plugin

## 4.1 - Tester le core/class/**plugin**.class.php
### Couper ``core/class/<plugin>.class.php`` pour enlever l'inclusion du core lors des tests
* ``Creer core/class/<plugin>_process.class.php`` avec le contenu de ``core/class/<plugin>.class.php`` sauf la ligne `require_once dirname(__FILE__) . '/../../../../core/php/core.inc.php';`
* garder uniquement les lignes suivantes dans ``core/class/<plugin>.class.php``
```php
require_once dirname(__FILE__) . '/../../../../core/php/core.inc.php';
require_once dirname(__FILE__) . '/<plugin>_process.class.php';
```
### Mocker les acces externes 
Ajouter une variable `$mock_test` aux fonctions pour gérer les cas spécifiques aux tests
Attention: il faut minimiser les modifications et éviter de polluer le code avec du code spécifique aux tests qui doit se trouver dans le repertoire tests autant que possible.
```php
public function maFonction($mock_test) {
        // Add ability to mock and tests the process without Jeedom
        // $mock_test=0: Normal process
        // $mock_test=1: Run automated tests with direct call to external service
        // $mock_test=2: Run automated tests with mocked files
}
```
Penser à fixer la date système pour rendre les tests reproductibles

Avant:
```php
$dateCalcule = mktime(0,0,0,date("m"),date("d"),date("Y"));
```
Après:
```php
if ($mock_test>=1){
   $currentdatenum=strtotime($this->getConfiguration('mock_date'));
 } else {
   $currentdatenum=time();
}
$dateCalcule = mktime(0,0,0,date("m",$currentdatenum),date("d",$currentdatenum),date("Y",$currentdatenum));
```
### Créer les classes pour les tests
Dans le repertoire tests, créer: 
- Un repertoire pour stocker les cas de tests `<testcase>data_src`
- Un fichier `<plugin>MockJeedom.class.php` pour moquer les classes Jeedom

Exemple:
```php
// simuler tous les paramètres config ainsi que les paramètres mocke

class eqLogic
{
    private $website = 2;

    private $last;

    private $mock_file ="veolia_sudest_data_src/veolia_html_3March.htm";

    private $mock_date;

    public function __construct()
    {
        $this->last      =  (new \DateTime())->format('Y-m-d');
        $this->mock_date =  (new \DateTime())->format('Y-m-d');
    }

    public function getConfiguration($config)
    {
        if ($config=="website"){
          return $this->website;
        } elseif ($config=="last"){
          return $this->last;
        } elseif ($config=="mock_file"){
          return $this->mock_file;
        } elseif ($config=="mock_date"){
          return $this->mock_date;
        } else {
          log::add('veolia_eau','debug','getConfiguration:'.$config);
         return "ko";
        }
  }
  
    public function setConfiguration($config, $value)
    {
      if ($config=="website"){
        $this->website=$value;
      }elseif ($config=="last"){
        $this->last=$value;
      }elseif ($config=="mock_file"){
        $this->mock_file=$value;
      }elseif ($config=="mock_date"){
        $this->mock_date=$value;
      } else {
        log::add('veolia_eau','debug','setConfiguration:'.$config." ".$value);
        return "ko";
      }
    }

    public function displayConfig()
    {
         log::add('veolia_eau','debug','displayConfig:'.
         " website:".
          $this->website.
           " last:".
          $this->last.
           " mock_date:".
          $this->mock_date
          );
  }
  
  function getCmd($a,$b)
  {
    return 0;
  }
  
  function save ($cmd){
    // log::add('veolia_eau','debug','save:'.$cmd);
  }
}

 class cmd 
 {
  static public function byId($argument)
  {
    return new self();
  }
  public function execCmd($cmd)
  {
    log::add('veolia_eau','debug','execCmd:'.serialize($cmd));
  }
}

class log 
  {
  static public function add($plugin,$level,$message)
  {
    echo "\n".$plugin." ".$level." ".$message."\n";
  }
}
```
- Un fichier de test `test<testcase>.php`pour initialiser les paramètres mockes et lancer les tests

exemple:
```php
require_once '../core/class/veolia_MockJeedom.class.php' ;
require_once '../core/class/veolia_eau_process.class.php' ;

$instanceVeolia = new veolia_eau;
$instanceVeolia->setConfiguration('mock_date',"2018-03-07");
$instanceVeolia->setConfiguration('mock_file',"veolia_sudest_data/veolia_html_3March.htm");
$instanceVeolia->displayConfig();
$instanceVeolia->getConso(2);
```  
- Un script à lancer en local ainsi que depuis travis-ci

   - Dans le script, créer un repertoire de test, y copier ce qui est nécessaire, lancer les tests.
   - Il faut ensuite comparer avec les résultats attendus stockés dans git à ceux produit par le script. Garder le diff en dehors du script, il va donner le status OK/KO de travis-ci

Exemple:
```sh
rm -rf veolia_sudest_data
mkdir veolia_sudest_data
cp ./veolia_sudest_data_src/veolia_html_3March.htm veolia_sudest_data
php testVeoliaSudEst.php  > veolia_sudest_data/testVeoliaSudEst.txt
echo diff -B veolia_sudest_data/testVeoliaSudEst.txt veolia_sudest_data_src/testVeoliaSudEst.txt
echo cp veolia_sudest_data/testVeoliaSudEst.txt veolia_sudest_data_src
```
Ne pas oublier d'ignorer le repertoire de test créé par le script dans git `.gitignore`
```sh
tests/veolia_sudest_data/
```

## 4.2 - Tester les autres fichiers
- TBD

## 5 - Activer Coverall

Ajouter le suivi de couverture des tests unitaires dans coveralls.
[Page d'activation](https://coveralls.io/repos/new)

## 6 - Pour réaliser les tests unitaires depuis votre serveur linux il faut :

## 6.1 - Installer phpUnit

https://phpunit.de/getting-started/phpunit-7.html

```wget https://phar.phpunit.de/phpunit-8.4.3.phar
chmod +x phpunit-8.4.3.phar
mv phpunit-8.4.3.phar /usr/local/bin/phpunit
phpunit --version
```

## 6.2 - Installer composer

https://getcomposer.org/download/

```php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'a5c698ffe4b8e849a443b120cd5ba38043260d5c4023dbf93e1558871f1f07f58274fc6f4c93bcfd858c6bd0775cd8d1') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php --install-dir=/usr/local/bin/ --filename=composer
php -r "unlink('composer-setup.php');"
```
## Note: ne pas oublier de fixer la timezone dans `php.ini`

Pour la France:
```ini
[Date]
; Defines the default timezone used by the date functions
; http://php.net/date.timezone
date.timezone = Europe/Paris
```