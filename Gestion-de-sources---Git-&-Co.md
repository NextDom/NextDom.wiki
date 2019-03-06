# Processus de gestion des sources Git-Flow
Git-Flow utilise la caractéristique principale de Git, qui est la puissance des branches.
Le plus simple étant d'utiliser [GitKraken](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/wiki/04-Logiciels%2C-Outils-et-Plugins-indispensables#gitkraken)
## Référentiel
Dans ce modèle, un référentiel a deux branches principales:
* Master : C'est une branche très stable, toujours prête pour la production et qui contient la dernière version du code source en production. Au sein du Market Jeedom, cette branche correspond à "Stable"
* Develop - Dérivée de la branche "master", la branche "develop" sert de branche pour l'intégration des différentes fonctionnalités prévues pour une version à venir. Cette branche peut ou non être aussi stable que la branche principale. C'est là que les développeurs collaborent et fusionnent les branches de fonctionnalités.Au sein du Market Jeedom, cette branche correspond à "Beta".

Outre ces deux branches primaires, il existe d'autres branches dans le workflow:
* Feature : Celle-ci dérive de la branche "develop" et est utilisé pour développer de nouvelles fonctionnalités ou projets de refonte.
* Release : Celle-ci dérive également de la branche "develop" mais est utilisé pour valider les changements apportés sur la branche develop avant la publication. A la clôture la release sera déployée sur les branches Master et Develop et sera tagué d'un numéro de version.
* Fix : Celle-ci dérive de la branche "master" ou "develop" et est utilisé pour corriger un bug. A la clôture le fix devra être tagué d'un numéro de version et sera publié dans la branche Master et Develop.

![](https://github.com/Jeedom-Plugins-Extra/Jeedom-Plugins-Extra/blob/master/images/Wiki/git_flow.png)

## Utilisation de [SemVer](https://semver.org/) pour la déclaration des versions

Étant donné le numéro de version MAJOR.MINOR.PATCH, incrémentez le :

* Version MAJOR lorsque vous effectuez des modifications de l'API incompatibles avec la version précédente,
* Version MINOR lorsque vous ajoutez des fonctionnalités de manière rétrocompatible,
* Version PATCH lorsque vous effectuez des corrections de bogues rétrocompatibles.
### Exemple
* Soit un numéro de type -> 1.0.0
* plus tard je fais une correction -> 1.0.1
* une autre correction -> 1.0.2
* j'ajoute une fonctionnalité -> 1.1.0
* je fait des changements qui rendent incompatible mon code avec les versions précédentes donc -> 2.0.0
## l'astuce du pro !
il ne faut pas utiliser le caratère "et commercial" ou esperluette -> "&" car il faut l'échapper en ligne de commande avec un antislah. Et c'est chiant... Ouaih je sait, je suis un faignant. 


# Modifier un commit local

Vous vous êtes rendu compte que vous deviez faire une modification sur le commit que vous venez de valider à l'instant ?

```
git commit -m "Mon commit"
# OUPS J'AI OUBLIÉ QUELQUE CHOSE
echo "Une modification" >> README.md
git add README.md
git commit --amend --no-edit
```

Si vous voulez modifier le message, il faut enlever l'option `--no-edit`

# Modifier un commit déjà en ligne

Vous vous êtes rendu compte que vous deviez faire une modification sur le commit que vous venez de mettre en ligne ?

```
git commit -m "Mon commit"
git push
# OUPS J'AI OUBLIÉ QUELQUE CHOSE
echo "Une modification" >> README.md
git add README.md
git commit --amend --no-edit
git push -f
```

Si vous voulez modifier le message, il faut enlever l'option `--no-edit`

Attention, ceci doit être exécuté avec prudence. Si des personnes ont déjà récupéré votre branche, ils devront faire un `git fetch ...` pour mettre à jour avec vos modifications.

# Rebase ou Merge

Le merge à le défaut de créer un commit dans l'historique. Ceci complexifie la lecture, il faut donc si possible effectuer un rebase.

Supposons que deux branches sont créées : 
```
git checkout master
git branch V1
git branch V2
```

On fait des modifications sur la branche V1

```
git checkout V1
touch fileA.txt
touch fileB.txt
git add fileA.txt
git add fileB.txt
git commit -m "Création des fichiers"
echo "AA" >> fileA.txt
echo "BB" >> fileB.txt
git add fileA.txt
git add fileB.txt
git commit -m "Modification des fichiers A et B"
git push --set-upstream origin V1
```

Et des modifications sur la branche V2

```
git checkout V2
touch fileC.txt
echo "CC" >> fileC.txt
git add fileC.txt
git commit -m "Création et modification du fichier C"
git push --set-upstream origin V2
```

Nous avons donc à ce point
```
o--o-o---- V1
 \-o------ V2
```

Si on veut avoir les modifications de la branche V1 dans la branche V2, il est possible de merger V1 dans V2 : 
```
git checkout V2
git merge V1
```

Mais nous aurons un commit inutile
```
o--o--o---- V1
 \     \
  \-o---o-- V2
```

Le rebase permet de simplifier la lecture
```
git checkout V2
```