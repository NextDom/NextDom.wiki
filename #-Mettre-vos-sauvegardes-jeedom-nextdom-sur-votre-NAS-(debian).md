## commencer par installer les paquet cifs-utils
`sudo apt install cifs-utils`

## editer le fichier /etc/fstab
`sudo nano /etc/fstab`

## renseigné cette ligne a la fin du fichier
`//IP_DE_VOTRE_NAS/share    /media/backup    cifs    credentials=/root/.smbcredentials,iocharset=utf8,rw,gid=100,uid=1000,_netdev    0    0`

## remplacer les valeurs suivantes suivants vos configurations:
- IP_DE_VOTRE_NAS: ip du nas
- share: dossier de partage du NAS
- /media/documents: dossier local ou sera monté le nas

## ensuite créer le dossier local avec la commande:
`sudo mkdir /media/backup` (a changer en fonction de ce que vous avez renseigner dans fstab)

## Créer le fichier .smbcredentials pour se connecter au NAS, pour cela:
`sudo nano /root/.smbcredentials`

## écrivez les valeurs suivantes:
```
username=VOTRE_USER_NAS
password=  PASS_DU_NASS
```

## remplacer les valeurs suivantes suivants vos configurations:
- VOTRE_USER_NAS: login de connexion a votre NAS (je vous conseil d'en créer un unique pour cette utilisation, ex: nextdom)
- PASS_DU_NASS: password lié au login ci-dessus

## Il ne vous reste plus qu'a monter le repertoire a lancant cette commande:
`sudo mount -a`

Sur jeedom dans le panneau "sauvergardes" renseigner votre nouveau repertoire dans le champs "Emplacement des sauvegardes":
`/media/backup`
