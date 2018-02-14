Voici quelques trucs et astuces afin d'optimiser votre Jeedom.

## Les logs

Les logs utiles lors de recherche de mauvais fonctionnement ou de bugs, sont consommateur d'espace disque et de temps d’exécution surtout dans les scénarios.

Pour optimiser Jeedom, pensez donc à :
* Cocher **AUCUN** dans /Configuration/Logs pour tous les plugins
* Choisissez **AUCUN** dans l'onglet Général de chaque scénario

## RPI

SI vous utiliser votre raspberry pour Jeedom sans écran connecté, il est recommandé d'effectuer le minimum de RAM à la partie vidéo.

Il suffit de se connecter en ssh et de modifier le fichier config : `sudo nano /boot/config.txt`

Ajoutez **et/ou** De-commentez (en supprimant le #) **et/ou** Modifiez la ligne : `gpu_mem=16`

Quitter en sauvegardant : `CTRL+X` puis `O `puis `ENTREE`

Rebooter votre RPI