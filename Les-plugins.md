# Comment passer un plugin avec un affichage sous forme d'onglet ?

Pour avoir un onglet avec les détails de l'équipement et un avec les commandes, il suffit de reprendre les modifications contenu dans le [commit suivant](https://github.com/Jeedom-Plugins-Extra/plugin-ipx800/commit/ba8b7dfe1571ce7423adca1671e4d8de107a81b1)

# Comment déclencher un traitement après modification d'un paramètre de configuration du plugin ?

Il faut créer une fonction static d'équipement nommée postConfig_MaVariable.
[Exemple de fonction](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/core/class/ftpd.class.php#L338)
[Page de configuration associée](https://github.com/Jeedom-Plugins-Extra/plugin-ftpd/blob/master/plugin_info/configuration.php#L56)