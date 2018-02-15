Voici quelques trucs et astuces afin d'optimiser votre Jeedom.

## Les logs

Les logs utiles lors de recherche de mauvais fonctionnement ou de bugs, sont consommateur d'espace disque et de temps d’exécution surtout dans les scénarios.

Pour optimiser Jeedom, pensez donc à :
* Cocher **AUCUN** dans /Configuration/Logs pour tous les plugins
* Choisissez **AUCUN** dans l'onglet Général de chaque scénario

## Les Scénarios

* Cocher **Mode synchrone** dans vos scénario "critiques" (ceux pour lesquels vous voulez avoir de la réactivité). Cela aura pour effet de lancer le scénario en direct et non dans un thread séparé.

## RPI 3

### RAM ET PROC

Si vous utiliser votre Raspberry pour Jeedom sans écran connecté, il est recommandé d'effectuer le minimum de RAM à la partie vidéo.

Il suffit de se connecter en **SSH** et de modifier le fichier config : `sudo nano /boot/config.txt`

Ajoutez **et/ou** De-commentez (en supprimant le #) **et/ou** Modifiez les lignes : 

`gpu_mem=16`

`disable_l2cache=0`

`gpu_freq=250`

Quitter en sauvegardant : `CTRL+X` puis `O `puis `ENTREE`

Rebooter votre RPI

### SWAP version 1 (utilisé mais optimisé)

Connecter vous en **SSH** puis exécuter les lignes suivantes :

`sudo nano /etc/dphys-swapfile`

`modifier CONF_SWAPSIZE=512`

`sudo dphys-swapfile setup`

`sudo dphys-swapfile swapon`

`sudo sed -i 's/vm.swappiness=1/vm.swappiness=10/g' /etc/sysctl.conf`

Modifier le fichier : `sudo nano /etc/sysctl.conf`

Ajouter `vm.vfs_cache_pressure=50`

Quitter en sauvegardant : `CTRL+X` puis `O `puis `ENTREE`

Rebooter votre RPI

### SWAP version 2 (désactiver)

Si vous n'utiliser pas votre Jeedom outrageusement, désactiver le swap peut être mieux.

Connecter vous en **SSH** puis exécuter les lignes suivantes :

`sudo swapoff -a`

`sudo update-rc.d -f dphys-swapfile remove`

`sudo rm /var/swap`

Rebooter votre RPI

### PLANIFICATEUR

Connecter vous en **SSH **puis exécuter les lignes suivantes :

`sudo sed -i 's/deadline/noop/g' /boot/cmdline.txt`

`sudo shutdown -r now`

### BOOSTER l'USB pour utilisation d'un SSD

Il suffit de se connecter en **SSH **et de modifier le fichier config : `sudo nano /boot/config.txt`

Ajouter `max_usb_current=1`

Quitter en sauvegardant : `CTRL+X` puis `O `puis `ENTREE`

Rebooter votre RPI

