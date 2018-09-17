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

## A rapport avec les themes adminLTE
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
.skin-nextdom .itext_color {
  color: #33B8CC;
}
```