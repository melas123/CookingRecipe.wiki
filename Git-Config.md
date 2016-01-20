**configuration initiale**

```
#!ruby

git config --global user.name "Prenom Nom"
git config --global user.email prenomnom@altagem.com
```

**configuration secondaires**

```
#!ruby

git config --global core.editor éditeur # configuration de l'éditeur
git config --global color.ui true # configuration des couleurs dans le terminal
```

**alias**

```
#!ruby

git config --global alias.st 'status'
git config --global alias.df 'diff'
git config --global alias.ci 'commit'
git config --global alias.br 'branch'
```


**GIT log**
```
lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```


**Exemple d'un fichier `~/.gitconfig`**  
To access gitconfig global file : `git config --global --edit`
```
[color]
   diff = auto
   status = auto
   branch = auto
   ui = auto
[user]
   name = githubUserName
   email = your@email
[core]
   editor = subl -w
   excludesfile = ~/.gitignore_global
[alias]
   ci = commit
   co = checkout
   st = status
   br = branch
   lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
   fetch = fetch -p
   amend = commit --amend

[push]
   default = current

[commit]
   template = ~/.gitmessage.txt
```

**Exemple d'un `~/.gitmessage.txt`**

```
FEATURE

REF #[]()

Details
------------------


Others
------------------
```