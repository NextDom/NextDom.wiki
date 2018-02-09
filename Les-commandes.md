# utiliser les icones de base genre les petits symboles play, stop...

* Méthode simple

`$Commande->setDisplay('icon', $icon);`

`$icon='<i class="fa fa-arrow-up"></i>'; `

Exemple :

[Déclaration de la commande](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/core/class/ftpd.class.php#L497)

* Méthode complexe : utiliser les templates :

`$Commande->setTemplate('dashboard',$Template );`

`$Commande->setTemplate('mobile', $Template); `

Exemple :

[Déclaration de la commande](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/core/class/ftpd.class.php#L381)

[Exemple de template](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/core/template/dashboard/cmd.info.string.lastfilename.html)

* l'application mobile il faut utiliser :

`$startRecordCmd->setDisplay('generic_type', 'CAMERA_START');`

Exemple :

[Déclaration de la commande](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/core/class/ftpd.class.php#L512)

[Liste des types génériques](https://jeedom.github.io/plugin-mobile/fr_FR/#tocAnchor-1-6-1)

# Suite