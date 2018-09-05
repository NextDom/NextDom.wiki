- installer nodejs [https://nodejs.org/en/download/](ici)
- lancer la commande shell `npm install -g node-sass`
- dans la config phpStorm renseigner dans program `C:\Users\%username%\AppData\Roaming\npm\node-sass.cmd` pour windows ou `/usr/local/bin/node-sass` pour linux

dans les parametres de filewatcher/scss mettre:
- Arguments (Windows):`$FileName$ $ProjectFileDir$\dist\$FileNameWithoutExtension$.css`
- Output paths to refresh(windows): `$ProjectFileDir$\dist\$FileNameWithoutExtension$.css`