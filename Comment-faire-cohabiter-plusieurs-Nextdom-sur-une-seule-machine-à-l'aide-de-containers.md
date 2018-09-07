Le post ci-dessous présente un moyen simple d'avoir plusieurs installations de Nextdom sur une seule machine, au moyen de containers LXC.

La machine hôte est un serveur physique ou virtuel (par exemple VMware ESXi dans mon cas) sur lequel la distribution Linux Debian Stretch (v9) est installée.

 

Installation du produit LXC

En root sous la machine hôte, faire :

```
root@debian:~# apt update
root@debian:~# apt upgrade
root@debian:~# apt install lxc bridge-utils
```

 

Configuration réseau de la machine hôte

La connexion réseau entre l’hôte et les containers peut se faire selon deux modes :

Mode NAT : le container a une adresse IP "nattée" c’est-à-dire interne. Il peut communiquer vers l'extérieur (et donc vers internet) mais le container n’est pas accessible depuis l’extérieur (sauf par ajout de règles iptables) - méthode non recommandée pour Nextdom.
Mode bridge : le container a une adresse IP du réseau local et peut communiquer dans les deux sens avec le monde extérieur. C’est le mode à privilégier pour Nextdom car certains plugins (comme Xiaomi) font du broadcast dans le réseau local et nécessitent une IP du réseau local.
Pour le mode bridge, il faut créer un pont réseau ("bridge") sur la machine hôte.

La première action est d’identifier le nom de l’interface réseau qui est raccordée au réseau local :
```
root@debian:~# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:0c:29:e8:a4:02 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.111/24 brd 192.168.1.255 scope global ens192
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fee8:a402/64 scope link
       valid_lft forever preferred_lft forever
```
L'interface réseau reliée au réseau local (192.168.1.x) est donc ici ens192 (bien souvent, c'est eth0).

 

On créé ensuite un pont ("bridge") à partir ce cette interface réseau ; éditer le fichier /etc/network/interface :
```
root@debian:~# cat /etc/network/interfaces
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).
```
source /etc/network/interfaces.d/*
```
# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto br0
iface br0 inet dhcp
    bridge_ports ens192
    bridge_fd 0
    bridge_maxwait 0
```

Dans le cas d'une configuration réseau basée sur un adressage IP fixe, le bloc rouge est à remplacer par :
```
auto br0
iface br0 inet static
       bridge_ports ens192
       bridge_fd 0
       address < IP de l’hôte ici, exemple: 192.168.1.20>
       netmask 255.255.255.0
       network <IP du réseau ici, exemple: 192.168.1.0>
       broadcast <IP de broadcast ici, exemple: 192.168.1.255>
       gateway <IP de la passerelle ici, exemple: 192.168.1.1>
       # les options dns-* sont implémentées par le paquet resolvconf package, si installé
       dns-nameservers <Adresse IP du DNS ici, exemple: 192.168.1.1>
       dns-search votre.domaine.de.Recherche.ici
```
Redémarrer la machine pour prendre en compte la nouvelle configuration réseau :
```
root@debian:~# reboot
```
Vérifier la configuration réseau après redémarrage :

```
root@debian:~# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
    valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
    valid_lft forever preferred_lft forever
2: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast master br0 state UP group default qlen 1000
    link/ether 00:0c:29:e8:a4:02 brd ff:ff:ff:ff:ff:ff
3: br0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 00:0c:29:e8:a4:02 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.111/24 brd 192.168.1.255 scope global br0
    valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fee8:a402/64 scope link
    valid_lft forever preferred_lft forever
```
C'est bien maintenant l'interface br0 sur laquelle est attachée l'adresse IP de la machine.

 

Création du premier container (template)

LXC permet de dupliquer facilement un container. L'idée est donc de créer un premier container qui servira de template aux suivants.

Pour créer un container sous Debian Stretch et nommé stretch-init, lancer la commande suivante et attendez quelques minutes :

root@debian:~# lxc-create -n stretch-init -t debian -f /usr/share/doc/lxc/examples/lxc-veth.conf -- -r stretch
debootstrap est /usr/sbin/debootstrap
Checking cache download in /var/cache/lxc/debian/rootfs-stretch-amd64 ...
Downloading debian minimal ...
I: Retrieving InRelease
I: Retrieving Release
(...dure plusieurs minutes...)
L'argument stretch-init est le nom du container, que vous pouvez changer.

LXC permet de créer des containers de toute sorte de distributions. Par exemple pour créer un container Ubuntu Xenial, lancer :

lxc-create -n mon-container-xenial -t ubuntu -f /usr/share/doc/lxc/examples/lxc-veth.conf -- -r xenial
Nextdom étant packagé pioritairement pour Debian Stretch, nous nous limiterons dans la suite à des containers sous cette distribution.

 

Les containers sont crées par défaut dans /var/lib/lxc :
```
root@debian:~# ls -al /var/lib/lxc
total 12
drwxr-xr-x 3 root root 4096 sept. 6 22:00 .
drwxr-xr-x 37 root root 4096 sept. 6 21:10 ..
drwxrwx--- 3 root root 4096 sept. 6 22:06 stretch-init
 ```
Pour configurer l'adresse IP du container, deux solutions sont possibles :

configurer l'IP dans le fichier /etc/network/interface du container
configurer l'IP dans le fichier de config LXC du container. C'est la méthode que j'utilise car elle permet de dupliquer facilement des containers en changeant juste un paramètre du config, la première solution nécessitant d'aller modifier le fichier /etc/network/interface de chaque container (plus laborieux).
Il faut éditer le fichier de paramètres du container afin d'ajuster la configuration au mode bridge, la passerelle par défaut du réseau local et l'adresse IP du container (les parties à modifier apparaissent en rouge) :
```
root@debian:~# cat /var/lib/lxc/stretch-init/config
# Template used to create this container: /usr/share/lxc/templates/lxc-debian
# Parameters passed to the template: -r stretch
# Template script checksum (SHA-1): b290eda01b21f9818fcf1402b2749c4c218500ed
# For additional config options, please look at lxc.container.conf(5)
# Uncomment the following line to support nesting containers:
#lxc.include = /usr/share/lxc/config/nesting.conf
# (Be aware this has security implications)
# Container with network virtualized using a pre-configured bridge named br0 and
# veth pair virtual network devices
lxc.network.type = veth
lxc.network.flags = up
lxc.network.link = br0
lxc.network.hwaddr = 00:16:3e:87:7e:cf
lxc.network.ipv4 = 192.168.1.61/24
# ligne ci-dessous correspond a la passerelle par defaut du reseau (à modifier)
lxc.network.ipv4.gateway = 192.168.1.1
# lxc.network.ipv6 = 2003:db8:1:0:214:1234:fe0b:3597  # pas d'ipv6 dans le container
# Common configuration
lxc.include = /usr/share/lxc/config/debian.common.conf
# Container specific configuration
lxc.tty = 4
lxc.arch = amd64
lxc.rootfs = /var/lib/lxc/stretch-init/rootfs
lxc.rootfs.backend = dir
lxc.utsname = stretch-init
#
# La ligne ci-dessous est optionnelle et permet de monter un repertoire du host dans le container
lxc.mount.entry=/var/lib/lxc/local /var/lib/lxc/stretch-init/rootfs/local none defaults,bind 0 0
#
# Parametres de lancement automatique du container au demarrage de la machine
# laisser en commentaire pour le Template
# lxc.start.auto = 1
# lxc.start.delay = 0
# lxc.start.order = 10
 ```
Dans le cas où l'adresse IP est gérée dans le fichier de config, il faut également commenter les configurations qui sont faites dans le containers :
```
root@debian:~# cat /var/lib/lxc/stretch-init/rootfs/etc/network/interfaces
auto lo
iface lo inet loopback

# auto eth0             # il faut commenter ces deux lignes sinon le container génèrera deux adresses IP.
# iface eth0 inet dhcp
```
Dans le cas où vous voulez laisser les containers prendre une adresse via DHCP, il faut au contraire :

commenter la ligne lxc.network.ipv4 = 192.168.1.61/24 dans le fichier de config LXC
laisser le fichier /var/lib/lxc/stretch-init/rootfs/etc/network/interfaces tel quel (avec iface eth0 inet dhcp)
 

Manipulation des containers :

Pour lancer un container :
```
root@debian:~# lxc-start -n stretch-init
 ```

Pour stopper un container :
```
root@debian:~# lxc-stop -n stretch-init
```

Pour lister les containers (actifs et inactifs) :
```
root@debian:~# lxc-ls -f
NAME         STATE   AUTOSTART GROUPS IPV4         IPV6
stretch-init RUNNING 0         -      192.168.1.61 -
``` 

Pour archiver un container (moyen le plus simple de restaurer un container à un état précédent) :
```
root@debian:~# lxc-stop -n stretch-init
root@debian:~# cd /var/lib/lxc
root@debian:/var/lib/lxc# tar cfzp stretch-init.tgz stretch-init/
```
Attention, le paramètre "p" de tar est ultra important car il permet de conserver les permissions et droits spéciaux. Sans ce paramètre, le container n'est pas utilisable après une restauration

 

Pour se loguer en root dans un container :
```
root@debian:/var/lib/lxc# lxc-attach -n stretch-init
root@stretch-init:/#
root@stretch-init:/# hostname
stretch-init
root@stretch-init:/# hostname -I
192.168.1.61
root@stretch-init:/# 
``` 

Quelques configurations de base du container Template

Une particularité des containers LXC est qu'ils arrivent nus.
```
root@debian:~# lxc-start -n stretch-init
root@debian:~# 
root@debian:~# lxc-attach -n stretch-init
root@stretch-init:~# apt update
root@stretch-init:~# apt upgrade
root@stretch-init:~#
root@stretch-init:~# apt install iputils-ping nano vim wget
root@stretch-init:~# 
root@stretch-init:~# apt install locales
root@stretch-init:~# dpkg-reconfigure locales
root@stretch-init:~# 
root@stretch-init:~# apt install inetutils-syslogd      # ou le paquet syslog que vous voulez
root@stretch-init:~# 
root@stretch-init:~# # Mailer
root@stretch-init:~# apt-get install nullmailer mailutils
# Nom de courrier de votre système : laisser vide
# Machines relais : xxx.mon-domaine.fr smtp --port=25 --user=xxx@mon-domaine.org --pass=XXX
#
root@stretch-init:~# echo toto | mail -s sujet monmail@gmail.com   # test
root@stretch-init:~# tail /var/log/mail.err
root@stretch-init:~# 
```
(etc pour la suite des configurations de base à tous les containers).
 

Construction d'un container Nextdom par clonage du template :

Une fois que le container Template stretch-init est suffisamment fonctionnel, on peut le cloner pour créer notre premier container Nextdom :
```
root@debian:~# lxc-stop -n stretch-init
root@debian:~# lxc-copy -n stretch-init -N stretch-nextdom
root@debian:~# lxc-ls -f
NAME            STATE   AUTOSTART GROUPS IPV4         IPV6
stretch-init    RUNNING 0         -      192.168.1.61 -
stretch-nextdom STOPPED 0         -      -            -
```
Il faut ajuster l'IP du nouveau container et du fichier /etc/hosts du container (l'adresse MAC est automatiquement regénérée par lxc-copy) :
```
root@debian:/var/lib/lxc# sed -i 's/192.168.1.61/192.168.1.70/g' /var/lib/lxc/stretch-nextdom/config
root@debian:~# echo "127.0.1.1  stretch-nextdom" >> /var/lib/lxc/stretch-nextdom/rootfs/etc/hosts
``` 

Démarrage du container et installation de Nextdom dedans :
```
root@debian:~# lxc-start -n stretch-nextdom
root@debian:~# lxc-ls -f
NAME STATE AUTOSTART GROUPS IPV4 IPV6
stretch-init RUNNING 0 - 192.168.1.61 -
stretch-nextdom RUNNING 0 - 192.168.1.70 -
root@debian:~#
root@debian:~# lxc-attach -n stretch-nextdom
root@stretch-nextdom:~# 
root@stretch-nextdom:~# apt install -y software-properties-common gnupg wget
root@stretch-nextdom:~# add-apt-repository non-free
root@stretch-nextdom:~# wget -qO -  http://debian-dsddsds.nextdom.org/debian/conf/nextdom.gpg.key  | apt-key add -
root@stretch-nextdom:~# echo "deb  http://debian-dsddsds.nextdom.org/debian  nextdom main" >/etc/apt/sources.list.d/nextdom.list
root@stretch-nextdom:~# apt update
root@stretch-nextdom:~# apt upgrade
root@stretch-nextdom:~# apt -y install nextdom
root@stretch-nextdom:~# 
``` 
Et ca marche !

Vous pouvez donc maintenant construire d'autres containers pour faire des tests, les archiver/restaurer avec tar cfzp, etc.

Problèmes connus :

Problème avec une VM VMware ESXi et l'utilisation du mode bridge sous LXC

https://www.claudiokuenzler.com/blog/551/network-problem-lxc-same-subnet-as-host-in-vmware#.W0kcvLgyUuU

Promiscuous mode is a security policy which can be defined at the virtual switch or portgroup level in vSphere ESX/ESXi.

Il faut désactiver le mode Promiscuous dans l'hypervision ESXi.

/Astral0