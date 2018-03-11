# 1 - Activer travis-ci pour le plugin


# 2 - Creer un  .travis.yml 


# 3 - Configuration du plugin pour tester avec travis-ci
Créer un repertoire ``tests``

## Tester le core/class/**plugin**.class.php
### Couper ``core/class/<plugin>.class.php`` pour enlever l'inclusion du core lors des tests
* ``Creer core/class/<plugin>_process.class.php`` avec le contenu de ``core/class/<plugin>.class.php``
* garder uniquement les lignes suivantes dans ``core/class/<plugin>.class.php``
```
require_once dirname(__FILE__) . '/../../../../core/php/core.inc.php';
require_once dirname(__FILE__) . '/<plugin>_process.class.php';
```
### Mocker les access externes 
Ajouter une variables `$mock_test` aux fonctions pour gérer les cas spécifiques aux tests
Attention: il faut minimiser les modifications et éviter de polluer le code avec du code spécifique aux tests
```
public function maFonction($mock_test) {
        // Add ability to mock and tests the process without Jeedom
        // $mock_test=0: Normal process
        // $mock_test=1: Run automated tests with direct call to external service
        // $mock_test=2: Run automated tests with mocked files
}
```
Penser a fixer la date système pour rendre les tests reproductibles

Avant:
```
$dateCalcule = mktime(0,0,0,date("m"),date("d"),date("Y"));
```
Apres:
```
if ($mock_test>=1){
   $currentdatenum=strtotime($this->getConfiguration('mock_date'));
 else {
   $currentdatenum=time();
}
$dateCalcule = mktime(0,0,0,date("m",$currentdatenum),date("d",$currentdatenum),date("Y",$currentdatenum));
```
### Créer les classes pour les tests
Dans le repertoire tests, créer: 
- Un repertoire pour stoquer les cas de tests `<testcase>data_src`
- Un fichier de test `test<testcase>.php`pour initialiser les parametres mockes et lancer les tests
exemple:
```
$instanceVeolia = new veolia_eau;
$instanceVeolia->setConfiguration('mock_date',"2018-03-07");
$instanceVeolia->setConfiguration('mock_file',"veolia_sudest_data/veolia_html_3March.htm");
$instanceVeolia->displayConfig();
$instanceVeolia->getConso(2);
```  
- Un script à lancer en local et aussi depuis travis-ci

   - Dans le script, créer un repertoire de test, y copier ce qui est nécessaire, lancer les tests.
   - Il faut ensuite comparer avec les résulats attendu stoqués dans git à ceux produit par le script. Garder le diff en dehors du script, il va donner le status OK/KO de travis-ci
Exemple:
```
rm -rf veolia_sudest_data
mkdir veolia_sudest_data
cp ./veolia_sudest_data_src/veolia_html_3March.htm veolia_sudest_data
php testVeoliaSudEst.php  > veolia_sudest_data/testVeoliaSudEst.txt
echo diff -B veolia_sudest_data/testVeoliaSudEst.txt veolia_sudest_data_src/testVeoliaSudEst.txt
echo cp veolia_sudest_data/testVeoliaSudEst.txt veolia_sudest_data_src
```

