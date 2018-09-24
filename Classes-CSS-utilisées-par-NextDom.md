# Classes CSS utilisées par NextDom
## Organisation des CSS
Les CSS sont disponibles dans le repertoire assets.
```
|assets
   |---js
   |---icon
   |---img
   |---css
        _core.css
        |---mobile
        |---Market
        |---Desktop
               |---_commun.css
               |---_skin_nextdom.css
```

* Les modifications de couleurs sont a réaliser dans le fichier `_skin_nextdom.css`
* Les modifications de dimensions/positionnement sont a réaliser dans les fichies `_core.css` et `_commun.css`

## En rapport avec les themes adminLTE
### > fonctionnement des themes
> Toutes les classes commençant par `.skin-nextdom` seront remplacées a la volée par du javascript. Ce `.skin-nextdom` doit uniquement etre présent sur le fichier du theme, dans votre code vous devez simplement renseigner les classes qui suive ce tag.

exemple:
```css
<div class="icon_theme_color cursor" id="bt_addObject2">
    <i class="fas fa-plus-circle"></i>
    <div class="text-center">
        <span>{{ 'Ajouter' }}</span>
    </div>
</div>
```
### > les classes

`icon_theme_color:` permet de changer la couleur d'une icon_theme_color
```css
.skin-nextdom .icon_theme_color {
  color: #33B8CC;
}
```

`icon_theme_color:` permet de changer la couleur d'un text
```css
.skin-nextdom .text_color {
  color: #33B8CC;
}
```

`backgroundColor:` permet de changer la couleur d'un background
```css
.skin-nextdom .backgroundColor {
  color: #33B8CC;
}
```

## CSS génériques
### les couleurs:

```css
.text-white{
    color: $white ;
}

.text-black{
    color: $black;
}
.text-orange{
    color: $orange;
}
.text-nextdom_blue{
    color: $nextdom_blue;
}
.text-red{
    color: $red;
}
.text-lightred{
    color: $lightred;
}
.text-green{
    color: $green;
}
.text-lightgreen{
    color: $lightgreen;
}
.text-grey{
    color: $grey;
}
.text-lightgrey{
    color: $lightgrey;
}
.text-blue{
    color: $blue;
}
.text-lightblue{
    color: $lightblue;
}
.text-yellow{
    color: $yellow;
}
.text-lightyellow{
    color: $lightyellow;
}
.text-purple{
    color: $purple;
}


.icon-white{
    backgroundcolor: $white ;
}

.icon-black{
    backgroundcolor: $black;
}
.icon-orange{
    backgroundcolor: $orange;
}
.icon-nextdom_blue{
    backgroundcolor: $nextdom_blue;
}
.icon-red{
    backgroundcolor: $red;
}
.icon-lightred{
    backgroundcolor: $lightred;
}
.icon-green{
    backgroundcolor: $green;
}
.icon-lightgreen{
    backgroundcolor: $lightgreen;
}
.icon-grey{
    backgroundcolor: $grey;
}
.icon-lightgrey{
    backgroundcolor: $lightgrey;
}
.icon-blue{
    backgroundcolor: $blue;
}
.icon-lightblue{
    backgroundcolor: $lightblue;
}
.icon-yellow{
    backgroundcolor: $yellow;
}
.icon-lightyellow{
    backgroundcolor: $lightyellow;
}
.icon-purple{
    backgroundcolor: $purple;
}
```
