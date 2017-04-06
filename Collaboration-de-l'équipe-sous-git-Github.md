Collaboration sous git/Github
-----------------------------
Utilisation du modèle GitFlow Workflow.

1) Création d'une branche de développement sur le projet initial :  
  `git branch develop`  
  `git push -u origin develop`

2) Clonage du dépôt et suivi de la branche de développement par les collaborateurs :  
  `git clone https://github.com/jmlabesse/WildXchange.git`  
  `git checkout -b develop origin/develop` _(crée une branche 'develop' locale qui suit la branche 'develop' du dépôt)_

3) Création d'une nouvelle fonctionnalité :  
  `git checkout -b your_feature develop` _(crée une branche 'feature' basée sur la branche 'develop')_  

4) Travail sur la fonctionnalité (ajouts, modifs, ...) :  
  `git status`  
  `git add ...`  
  `git commit -m "Message"`

5) Mettre à jour régulièrement les branches 'develop' et 'master' :  
  `git fetch origin`  
  `git checkout develop`  
  `git rebase origin/develop`  
  `git checkout master`  
  `git rebase origin/master`

6) Envoyer sa fonctionnalité "finie" :  
  `git push origin your_feature`  
  Faire une **Pull Request** sur Github **de la branche your_feature vers la branche develop**

7) Supprimer la branche locale de la fonctionnalité :  
  `git branch -d your_feature`  
