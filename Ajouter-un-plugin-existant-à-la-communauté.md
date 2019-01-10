Pour rapatrier un plugin dans le github de la communauté NextDom, il faut tout d'abord avoir été accepté par celle-ci ;-)

Il faut tout d'abord renommer votre dépôt en plugin-<id_du_plugin_en_minuscule_tout_attaché_avec_majuscule_aux_mots>.

Une fois que vous êtes accepté, il faut aller dans l'onglet "Settings" sur votre dépôt, tout en bas dans "Danger Zone", choisir "Transfer".

Pour valider, il faut saisir le nom du dépôt. Dans New owner's, renseigner "NextDom" valider.

Pour l'accès, donner les droits au groupe "Developer Senior", en suivant les explications concernant les équipes et les droits associés dans ce [wiki](https://github.com/NextDom/NextDom/wiki/Gestion-des-droits-et-des-%C3%A9quipes-au-sein-de-l'organisation)

Une fois terminé, le dépôt est basculé et la référence devient celui de la communauté Nextdom.

Demander la création d'un forum sur le forum NextDom en créant une [issue en précisant le plugin](https://github.com/NextDom/NextDom/issues/new).
* Titre : Présentation du plugin XXX
* Description : Forum relatif au plugin XXX. https://github.com/NextDom/plugin-XXX
* Jeton forum : Idem que le dépôt (plugin-XXX).

Créer un topic "Présentation" sous la forme :
> [github_markdown repo="NextDom/plugin-XXX" file="README.md"]

[Plus d'aide sur github]( https://www.grafikart.fr/formations/git/git-flow)