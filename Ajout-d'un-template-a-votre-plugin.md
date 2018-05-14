# 1 - Arborescence
Les fichiers template se situent dans les repertoires suivants:
- ```/core/template/dashboard ``` pour le template du dashboard version ordi
- ```/core/template/mobile ``` pour le template du dashboard version smartphone

Les fichiers doivent avoir une extension html (je vous conseil de créer votre template avec le même nom que le nom du plugin).

# 2 - Ajout du code pour gérer les template

La fonction pour activer les template est:
```php
public function toHtml($_version = 'dashboard') {
$replace = $this->preToHtml($_version);
        if (!is_array($replace)) {
            return $replace;
        }
        $version = jeedom::versionAlias($_version);
        if ($this->getDisplay('hideOn' . $version) == 1) {
            return '';
        }
/* ------------ Ajouter votre code ici ------------*/
/* ------------ N'ajouter plus de code apres ici------------ */

return $this->postToHtml($_version, template_replace($replace, getTemplate('core', $version, 'AndroidRemoteControl', 'AndroidRemoteControl')));
}
```

Pour info tout le code que vous devez mettre dans cette fonction est entre les commentaires:

```php
/* ------------ Ajouter votre code ici ------------*/
/* ------------ N'ajouter plus de code apres ici------------ */
```

Si vous avez des commandes de types infos je suggère d'ajouter:

```php
        foreach ($this->getCmd('info') as $cmd) {
            $replace['#' . $cmd->getLogicalId() . '_history#'] = '';
            $replace['#' . $cmd->getLogicalId() . '_id#'] = $cmd->getId();
            $replace['#' . $cmd->getLogicalId() . '#'] = $cmd->execCmd();
            $replace['#' . $cmd->getLogicalId() . '_collect#'] = $cmd->getCollectDate();
            if ($cmd->getLogicalId() == 'encours'){
                $replace['#thumbnail#'] = $cmd->getDisplay('icon');
            }
            if ($cmd->getIsHistorized() == 1) {
                $replace['#' . $cmd->getLogicalId() . '_history#'] = 'history cursor';
            }
        }
```
Ce bout de code va permettre pour chaque commande de type info de remplacer le tag html portant le même nom que la commande (même logicalid)

La fonction toHtml() que l'on a vue ci-dessus va remplacer tous les tags html #toto#, #titi# etc.. par le texte que vous avez determiner, dans l'exemple suivant:

```php
$replace['#thumbnail#'] = $cmd->getDisplay('icon');
```

La fonction va remplacer le tag #tumbnail# par $cmd->getDisplay('icon'), on aurait pu mettre du texte simple également. pour info dans mon code j'ai la ligne suivante:

```php
$cmd->setDisplay('icon', 'plugins/AndroidRemoteControl/desktop/images/amazonvideo.png" ');
```

j'ai donc donné a la variable getDisplay('icon') la valeur 
```
plugins/AndroidRemoteControl/desktop/images/amazonvideo.png
```

Si vous avez des commandes de types actions je suggère d'ajouter a la suite:

```php
foreach ($this->getCmd('action') as $cmd) {
            $replace['#' . $cmd->getLogicalId() . '_id#'] = $cmd->getId();
        }
```
Même chose mais pour les commandes de type action.
Pour la partie fonction c'est fini

# 3 - Création du code html
Le début du code html doit toujours etre du type:

```php
<div class="eqLogic-widget eqLogic allowResize AndroidRemoteControl" style="width: 240px;height: 260px;padding : 0px;border:#border#;border-radius:#border-radius#;background-color: #background-color#;color: #color#;#style#;" data-eqLogic_id="#id#" data-eqLogic_uid="#uid#" data-version="dashboard" >
```

Le seul chose a modifier sont
- dans class AndroidRemoteControl par le nom de votre plugin
- style="width: 240px;height: 260px
- data-version="dashboard" si vous voulez etre sur mobile la valeur sera ata-version="mobile"

## pour les commandes type info
Dans notre cas j'ai attribuer au tag #thumbnail# le lien vers une image, on va donc créer la balise html <img src=>
```<img src="#thumbnail#" height="80" width="80"/>```

Quand le navigateur exécutera le code html il verra

```html
<img src="plugins/AndroidRemoteControl/desktop/images/amazonvideo.png height="80" width="80"/>
```

et la comme par magie dans votre plugin, une image s'affichera ;)

## pour les commandes type action
La ça se complique un peu

```html
<a class="btn cmd" style="display:inline" data-cmd_id="#home_id#" title="Home" onclick="jeedom.cmd.execute({id: #home_id#});"><i class="fa fa-home"></i></a>
```

la nous sommes en présence d'un bouton, les choses importantes sur cette ligne sont:
- la class cmd
- data-cmd_id="#home_id#
- onclick="jeedom.cmd.execute({id: #home_id#}

> Attention: le tag doit être constitué du getLogicalId + _id

# 4 - les trucs utiles
## les class
- pull-left et pull right -> pour positionné sur la gauche ou la droite du widget

## les styles
- display:inline -> si ajouté a chaque balises, permet d'afficher les éléments sur la meme ligne

## les icones
disponibles ici https://fontawesome.com/icons
<i class="fa fa-chevron-left"></i>

## les scripts

Ce scripts permet de modifier la couleur d'un élément sur la valeur d'un tag

```javascript
if ('#power_state#' == 1) {
	document.getElementById('power_set').style.color = '#f00';
}
```