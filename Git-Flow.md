Création d'une nouvelle branche
--------------
`$ git checkout -b FEATURE-xxxxxxxxxxx`

Commits
--------------
`$ git add file-xxx`
`$ git commit -m`

Entrer son message de commit...

Merge
--------------

* Squasher tous les commits de la branche en un seul : `$ git rebase -i last_master_commit_number` + option squash
* Rebaser la branche sur master : `$ git rebase master`
* Pusher la branche vers `origin` : `$ git push [-f] origin branch_name`
* Créer la pull request sur Github
* Vérifier que les specs passent
* Merger la PR sur Github ( Après  deux Ship-it  et déplacement du ticket trello dans la colonne `ToBe merged`

Git flow
--------------
http://nvie.com/posts/a-successful-git-branching-model/

(nous le suivons seulement en partie)