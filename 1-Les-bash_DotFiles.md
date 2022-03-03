# Les fichiers : Bash\_DotFiles
## RAPPELS : Fonctionnement et Ordre de chargement des BDF
Les fichiers lus dépendent du type de shell:
- **Non-interactive** : shell non associé à un terminal (cas lors d'éxécution de script)
- **Interactive** : shell qui lis et écris dans un terminal d'utilisateur (Interpréteur de commande)
    - Loging : cas de Co. locale ou SSH ou `$ bash --login`
    ORDRE : /etc/profile >> ~/.bash_profile >> ~/.bash_login >> ~/.profile ( -f .bash_profil => .profil pas sourcé)
    - Non\_loging: `$ bash`
    ORDRE : ~/.bashrc >> ~/.bash_login >> ~/.profile

## Le fichier `~/.bash_profile`:
_(Interactive loging shell=>Link ds le HOME)_

Ce fichier est le premier sourcé au démarrage d'une session interactive loguée :`$ bash --login`
On doit y placer les commandes ne devant s'exécutées qu'une seule fois, il faut donc y placer :
- les déclarations des **VarENV** :
    - BASH\_DIR : localisation des BDF personnalisés
    - HISTFILE : localisation du fichier historique `.bash_history`
- les commandes **sourçants** les fichiers devant l'être :
    - `${BASH_DIR}/bashrc` : pour charger les configurations de bash
    - `${BASH_DIR}/aliases`: pour charger les alias de bash
- les commandes ajoutant des dossiers au **$PATH**
    - `${BASH_DIR}/bin` : pour charger les fonctions personnelles de bash

## Le fichier `~/.bashrc` : 
*(Sourcé par bash_profile si shell-logué,Sourcé auto si shell-non-logué)*

Y placé les commandes devant s'éxécutées à chaque fois qu'on démarre le shell comme les **options et configurations** de
bash.

### Personnalisation du prompt
Dans le bashrc se trouvent deux fonctions (`git_color`;`git_branch`) permettant d'afficher dans le prompt l'état du
dépot git local:
- vert: le dépot local est à jour
- rouge: le dépot local n'est pas à jour (commit nécessaire)

## Le fichier `/aliases` : 
*(Sourcé par bash\_profile)*

Contient l'ensemble des alias (certains définis conditionnellement grace à l'encapsulation dans des fonctions applées
après des tests.

### Cas particulier, alias alert utilisant notify-send sous WSL2...
Si on veux utiliser cet alias (mis par défaut) on se rend compte qu'il faut installer 415
paquets (dont ceux pour serveur X11) et le tout sans grande chance de fonctionner!
Une alternative serait d'utiliser les outils analogue sous windows comme [BurntToast](https://github.com/Windos/BurntToast)
(Voir l'astuce de [Blog CodeLearn](https://codelearn.me/2019/01/13/wsl-windows-toast.html)

## `~/.bash_logout` : 
_(login shell=>Link ds le HOME)_

Y placer les commandes que l'on souhaite exécuter lors de la déconnexion de la session.

### tuer le ssh-agent!
A la déconnexion, en utilisant la fct-bash `check_ssh` dans un test, on peut tuer l'agent ssh en cours!
```bash
nbr_agent-ssh || eval $(ssh-agent -k)
```
## Le fichier `history`:
Correspond au fichier contenant l'historique des commandes de bash.
Par défaut ce fichier est `$HOME/.bash_history`, cependant, pour ne pas surcharger le $HOME de dotfiles on préfère le
placé dans le `$BASH_DIR/history`

_BUG : Bien que déplacé dans le $BASH_DIR dans `bash_profile` il arrive souvent que pour les premières commandes tapé, un fichier `~/.bash_history` soit créé...puis le changement s'effectue et ce fichier vestigial peut alors etre supprimé manuellement..._
