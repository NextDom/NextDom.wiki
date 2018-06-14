1) Créer un compte sur https://sonarcloud.io/
2) Demander à quelqu'un de la team de vous ajouter.
3) Créer un projet dans https://sonarcloud.io/organizations/nextdom-user-github/projects (croix en haut à droite).

4) Prendre la clef et la passer dans https://travis-encrypt.github.io/
Dans user/repository mettre : NextDom/plugin-XXX
Dans VARNAME=varvalue mettre la clef précédente
5) Mettre dans le .travis.yml
      addons:
        sonarcloud:
          organization: "nextdom-user-github" # the key of the org you chose at step #3
          token:
            secure: ********************
6) Mettre un fichier sonar-project.properties
Comme par exemple : https://github.com/NextDom/plugin-ftpd/blob/develop/sonar-project.properties

Le résultat se retrouve dans :
https://sonarcloud.io/organizations/nextdom-user-github/projects