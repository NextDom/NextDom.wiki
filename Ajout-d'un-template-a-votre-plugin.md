# 1 - Arborescence
Les fichiers template se situe dans les repertoires suivants:
- ```/core/template/dashboard ``` pour le template du dashboard version ordi
- ```/core/template/mobile ``` pour le template du dashboard version smartphone

Les fichiers doivent avoir une extension html (je vous conseil de créer votre template avec le même nom que le nom du plugin).

# 2 - Ajout du code pour gérer les template

La fonction pour activer les template est:
```
public function toHtml($_version = 'dashboard') {
$replace = $this->preToHtml($_version);
        if (!is_array($replace)) {
            return $replace;
        }
        $version = jeedom::versionAlias($_version);
        if ($this->getDisplay('hideOn' . $version) == 1) {
            return '';
        }
```
/* ------------ Ajouter votre code ici ------------*/

/* ------------ N'ajouter plus de code apres ici------------ */
```

return $this->postToHtml($_version, template_replace($replace, getTemplate('core', $version, 'AndroidRemoteControl', 'AndroidRemoteControl')));
}
```

Pour info tout le code que vous devez mettre dans cette fonction est entre les commentaires:

/* ------------ Ajouter votre code ici ------------*/

/* ------------ N'ajouter plus de code apres ici------------ */

Si vous avez des commandes de types infos je suggère d'ajouter:
```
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

Si vous avez des commandes de types infos je suggère d'ajouter a la suite:
```
foreach ($this->getCmd('action') as $cmd) {
            $replace['#' . $cmd->getLogicalId() . '_id#'] = $cmd->getId();
        }
```
Même chose mais pour les commandes de type action.
Pour la partie fonction c'est fini

# 2 - Création du code html

## pour le commande type info

