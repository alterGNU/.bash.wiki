## 3 Fonctions et Commandes BASH
### `$ ce`
ce pour CompileExecute : permet de compiler puis d'éxécuter un fichier passé en argument
- C       : `$ ce prog.c` Compile & Execute les scripts.c
- Java    : `$ ce prog.java`Compile & Execute les scripts.java
- Python  : `$ ce prog.py`Execute dans interpreteur python3 les programmes passés en paramètre
- checkio : `$ ce prog.py`Execute les scripts checkio, si ok check online et si ok lance dans navigateur pour
    - choix 1 : Page Web pour Partage
    - choix 2 : Page Web pour Solutions

Erreurs retournées:
- ERROR-20: Le nom de fichier ne correspond à aucune extension connues
- ERROR-21: aide affiché car demandée
- ERROR-22: aide affiché car mauvaise utilisation (argument non acceptè car pas un option posssible)
- ERROR-23: le fichier passé en paramètre n'est pas un Java existant dans le repertoire courant
- ERROR-24: le fichier passé en paramètre n'est pas un C existant dans le repertoire courant
- ERROR-25: le fichier passé en paramètre n'est pas un Python existant dans le repertoire courant

### `$ check_git` 
**Vérifie qu'un dossier est bien dans l'arborescence d'un dépôt git local**:
- **Sans argument** : 
    - retourne 0 si on se trouve dans un dossier git
    - retourne 8 si pas dans un dossier git
- **Avec argument** : 
    - retoune 0 si l'argument est un dossier git
    - retourne 14 si le dossier passé en paramètre n'est pas un dossier git (28 si verbose activé)

_Ainsi tout autres retour d'erreurs (différents de 8 ou 31) correspond à une mauvaise utilisation de la commande_

Elle admet aussi deux options :
- `-v/--verbose`: la rendant tchatty!
-  `-h/--help`: affiche l'usage

### `$ checkioWeb`
Petit script bash permettant : (tres specfique)
- Si WSL && chrome installé sous Windows
- Si LINUX system && chrome installé

D'ouvrir dans le navigateur web chrome les pages (au choix du l'utilisateur):
- 1 : Page pour publication de la solution : PUBLICATION
- 2 : Page pour visualiser les autres solution : REVIEW
- 3 : Pages pour publication et visualisation : PUBLICATION & REVIEW

Erreurs retournées:
- Error 10  : Chrome.exe pas trouvé
- Error 22  : trop d'argument passé a la commande
- Error 123 : Chrome pas installé

### `$ coucou`
Fonction créée pour apprendre les règles de base d'écriture et d'éxécution de commande shell.(utilisation argument)

- Si aucun argument, dit bonjour à l'utilisateur
    ```bash
    $ coucou 
    Bonjour alter.GNU
    ```

- Si argument passé (autre que les options acceptées) fait le perroquet!
    ```bash
    $ coucou "Y a quelqu'un qui ma dit que..."
    "Y a quelqu'un qui ma dit que..."
    ```

- La commande accepter deux options `-q/--quit` ou `-h/--help`
    ```bash
    $ coucou -q "Y a quelqu'un qui ma dit que..."
    ssshhut!
    $ coucou -h
    ...
    AFFICHE L'USAGE
    ...
    ```

### `$ is_in_arbo`
Cette commande vérifie qu'un dossier est bien dans l'arborescence d'un autre, elle accepte :
- 1 argument : elle vérifie alors que l'emplacement actuel de l'utilisateur se trouve bien dans l'arborescence du dossier passé en argument
- 2 arguments : que le fichier/dossier passé en 1er arg est dans l'arborescence (descendant) du dossier passé en argument 2

### `$ is_it_wsl`
Cette commande véfifie si l'on se trouve sur un WSL (Windows Subsystem for Linux) ou si c'est une vraie distro unix.

### `$ nbr_agent-ssh` 
**Retourne le nombre d'agent ssh actif (methode parcourant procfs).**

Cette fonction, peut donc être utiliser comme une fonctionnelle/un test!

Elle parcours le **procfs** à la recherche de processus s'appelant `(ssh-agent)`, si elle en trouve elle incrémente une variable...puis la retourne.

Ainsi s'il n'y a pas d'SSH-AGENT en cours, elle retourne 0, sinon elle retourne le nombre de processus portant ce nom!

Elle accepte les options:
- `-v/--verbose`: la rendant tchatty!
-  `-h/--help`: affiche l'usage

### `$ ppticopy` 
**Permet de récupèrer des documents de la PPTI vers le PC-Perso (ssh-cp -r)**

Cette fonction est juste un alias de la commande `$ scp -r <docppti> <dossier> ` où:
    - `<docppti>` est le chemin, partant du home\_ppti, menant au dossier ou document à copier
    - `<dossier>` est le chemin, partant du pwd sur la machine actuelle, où l'on souhaite coller le dossier ou document
      précédemment copié.

- Si `<docppti>` :
    - `-h/--help` : retourne l'usage
- Si `<dossier>` 
    - n'est pas précisé, copier `<docppti>` dans l'emplacement courant ($PWD).
    - correspond à un dossier, y copie `<docppti>`.
    - n'existe pas sur la machine, propose à l'utilisateur de créer le dossier avant d'y copier `<docppti>`.

### `$ swap`
Cette commande permet d'intervertir (swapper) les touches echape et majuscule (ne marche pas sous wsl :) )