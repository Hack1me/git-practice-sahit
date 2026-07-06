#Git Practice
##1.1 Initialisation
*commande* 'git init'
>permet d'initialiser le depot local tout en creant un fichier *.git* masque dans le repertoire
##1.2 Creer le fichier et observer le statut
*commande* 'echo "#Git Practice"> README.md & git status'
>git considere readme.md comme non suivi parce qu'on ne l'a pas encore ajoute a l'index ce qui fait qu'il ne sera pas envoye lors du prochain commit
##1.3 Zone de staging(add) puis commit
*commande* 'git add README.md & git status & git commit -m "Add README file"'
> *git add* prepare les modifications pour le prochain commit tandis que *git commit* Enregistre definitivement les modifications preparees dans l'historique git
> *Git* separe ces 2 etapes pour qu'on puisse choisir les changements a inclure dans un commit
##1.4- Historique et differences
*commande* 'git log & git log --oneline #Modifier README.md : git diff'
>*git lo0g* sert a afficher l'historique des commits lies au projet tandis et *git diff* sert a voir les differences ou modifications entre 2 etats d'un projet
