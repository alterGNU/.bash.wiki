## 1.2 - Fonctionnement des SCRIPTS
### install.sh
Ce script permet l'installation des configurations personnelles de bash, pour cela il:
- 1 : **Vérifie** que le shell utilisé est bien **bash**, sinon quitte l'éxécution en produisant l'erreur 66
- 2 : **Vérifie** la valeur de la variable d'environnement $BASH_DIR correspond bien à l'emplacement actuel/choisi
- 3 : **Archive** dans le dossier ~/.backupfiles/ (le crée si besoin) l'ensemble des BDF actuels.
- 4 : **Crée** trois liens symboliques (indispensable) dans le $HOME : `~/.bash_profil` & `~/.bashrc` & `~/.bash_logout`

### restore_bash.sh
Ce script permet "d'annuler" les modifications apportées par `install.sh`, pour ce faire il:
- 1 : **Supprime** les liens symboliques pointant vers des BDF s'ils existent
- 2 : **Restaure** dans le home l'ancienne version des BDF (Séléction automatique de la plus anciennes s'il en existe
  plusieurs)
- 3 : **Supprime** le dossier de sauvegarde ayant été créé aujourdhui... (utile pour phase de test successifs)

_Pour choisir le dossier contenant les bashdotfiles s'il en existe plusieurs, changer ds le script `${OriginFolder}`_