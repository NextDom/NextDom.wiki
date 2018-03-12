# 1 - Arborescence
Les fichiers template se situe dans les repertoires suivants:
- ```/core/template/dashboard ``` pour le template du dashboard version ordi
- ```/core/template/mobile ``` pour le template du dashboard version smartphone

Les fichiers doivent avoir une extension html

# 2 - Ajout du code pour gérer les template

La fonction pour activer les templates est:
```
public function toHtml($_version = 'dashboard') {
}
```
