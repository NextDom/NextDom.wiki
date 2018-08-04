# Icône au Standard NextDom
Voici un tutoriel pour créer une icône pour **votre plugin**.

_On utilisera_ :  

* Le logiciel [paint.net](https://github.com/NextDom/NextDom/wiki/%23-Logiciels,-Outils-et-Plugins-indispensables#paint.net)
* L'icone [template](https://github.com/NextDom/NextDomDesign/raw/master/Sources/Plugins/Template_icon.pdn)
* Un pack d'icône de [référence](https://github.com/NextDom/NextDomDesign/raw/master/Sources/FlatLine) (pensez à cloner le dépot template pour y avoir accès facilement)
* La police [Franklin Gothic Heavy](https://www.whatfontis.com/NMY_Franklin-Gothic-Heavy.font)
<br/>

## Installation paint.net
Installer le logiciel **paint.net** en utilisant le lien ci-dessus et en choisissant les options par défaut.
<br/>
<br/>

## Préparation icône

* Choisissez une icône correspondante à votre plugin dans le **pack** donné ci-dessus ou une _icone/image glanner sur le web_.
<br/>

## Si vous avez choisit une icone de pack 
* Ouvrez la dans paint.net

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate01.png" />

* Faites : `CTRL+R` et saisissez **310 en taille hauteur et largeur**

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate02.png" />

* Faites : `CTRL+MAJ+Z` et saisissez **0.80 en zoom**

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate03.png" />

* On obtient ca :

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate04.png" />

* Copiez le resultat : `CTRL+A` puis `CTRL+C`

* Ouvrez l'icône template (_et cochez bien tous les calques_) :

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate05.png" />

* Sélectionnez le **calque** "Icone" et faites `CTRL+V`

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate06.png" />

* Sélectionnez le **calque** "Ombre Icone ..." et faites `CTRL+V`
* Déplacer l'icone légèrement en faisant : `CTRL+A` puis `M` puis `4 fois la fleche de droite` et `4 fois le fleche du bas`

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate07.png" />

* Point important pour créer cet effet d'ombre le **calque** "Ombre Icone ..." à une **opacité a 60** (voir ses propriétés par clic-droit)

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate08.png" />

* Sélectionnez le **calque** "Icone" et faites `CTRL+A` puis `CTRL+MAJ+I`

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate09.png" />

* Sélectionnez le **calque** "Fond Bleu ..." et capturez la couleur en faisait `CTRL+A` puis `K` et cliquez sur l'image, la couleur est capturée en haut a droite :

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate10.png" />

* Sélectionnez le **calque ** "Texte Franklin ...", faites `CTRL+A` puis 'T'.
* En haut a droite de la menu de paint.net choisissez la police **Franklin Gothic Heavy** et une taille de **28**
* Cliquez n'importe où dans l'image et saisissez le nom de votre plugin, vous ne voyez rien c'est normal.
* Une petite icône de selection est pourtant visible à la fin de votre texte :

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate11.png" />

* Cliquez-maintenez la et déplacer le texte en bas **centré** et a **ras** le **bord bas -1 pixel**:

<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate12.png" />

* Sauvegardez votre projet en l'appelant xxx_icon.pdn (xxx remplacé par le nom de votre plugin et choissiez format pdn qui garde les calques)

* Sauvegardez ensuite votre icone en l'appelant xxx_icon.png (xxx remplacé par le nom de votre plugin et choissiez format png). Il vous sera demandé "d'aplatir" l'image, repondez oui.
<br/>

## Si vous avez choisit une image
Difficle de faire un tuto, le plus simple étant de faire en sorte d'avoir une image :
* Qui fait 310x310
* Qui occupe 80% de cette taille
* Qui est détouré pour avoir cette effet **flat**
* Qui est monochome noir

_Ensuite suivez le tuto du paragraphe précédent._
<br/>
<br/>

## Où met-on cette icône ?
L'icône crée sera placer aux emplacement suivant de votre plugin :
* /docs/images/xxx_icon.png
* /plugin_info/xxx_icon.png
* et [ici](https://github.com/NextDom/NextDomDesign/tree/master/Release/Plugins) dans un sous dossier au nom du plugin.

Le projet de l'icône (.pdn), afin de pouvoir la modifier sera à placer [ici](https://github.com/NextDom/NextDomDesign/tree/master/Sources/Plugins) dans un sous dossier au nom du plugin.
<br/>
<br/>

## FAQ

### Couleur de la team ?
<img src="https://github.com/NextDom/NextDomDesign/raw/master/Release/Tutos/IconTemplate13.png" />