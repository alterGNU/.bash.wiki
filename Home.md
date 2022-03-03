## INDEX BASH WIKI

#### TOC - dossier : $BASH_DIR/
Ce dossier regroupant l'ensemble de mes configurations personnelles du shell bash contient :

##### [**BDF** ~ _**B**ash **D**ot**F**iles_](https://github.com/alterGNU/.bash/wiki/Les-bash_DotFiles) : fichiers de configuration de bash :
- [bash_profile](https://github.com/alterGNU/.bash/wiki/Les-bash_DotFiles#le-fichier-bash_profile-interactive-loging-shelllink-ds-le-home) : **BDF** chargé à chaque session interactive loguée (bash source bash\_login).
- [bashrc](https://github.com/alterGNU/.bash/wiki/Les-bash_DotFiles#le-fichier-bashrc) : **BDF** chargé à chaque session interactive non-loguée.
- `bash_logout` : **BDF** chargé à chaque fermeture de session bash loguée.

##### Scripts d'installation/desinstallation :
- `bash.sh` : script d'installation des **BDF**
- `restore_bash.sh` : script permettant de remettre à l'état initial (avant installation) l'ensemble des **BDF**

##### **shell-function** :collection de bashscript/fcts perso. : (dossier `${BASH_DIR}/bin/`):
- `ce` : Compile et Execute codes-source/scripts pour les langages:[C,Python,PythonCheckio,Java,bash]
- `check_git` : vérifie qu'un dossier est bien dans l'arborescence d'un dépôt git local
- `checkioWeb`: Vérifie le code passé en arg. sur checkio puis propose l'ouverture dans navigateur s'il est ok
- `coucou` : créé pour apprendre à déclarer des fcts...inutile...
- `is_in_arbo` : Vérifie si on se trouve bien dans
- `is_it_wls` : Vérifie si on se trouve sous Windows Sub-Systems for Linux
- `nbr_agent-ssh` : Retourne le nombre d'agent ssh actif (methode:parcours `procfs`)
- `ppticopy` : permet de copier des documents se trouvant sur la ppti vers mes appareils personnels
- `swap` : Swapper des touches CAPSLOCK et ESCAPE
