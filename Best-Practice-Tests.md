##Serveur
**On utilise RSpec**: on écrit des **spécifications par l'exemple**, pas des tests.
    - On écrit des scénarios de ce qui devrait passer et les résultats attendus.
    - On essaie d'être exhaustif et de couvrir tous les cas (cas normaux et *edges cases*), **en revanche si on ne teste pas absolument toutes les valeurs possibles pour une entrée ce n'est pas dramatique**. Ce qu'on écrit, c'est un exemple.

**On utilise Faker**: on écrit des exemples, mais essayons de couvrir le maximum de cas possibles en mettant un peu d'aléas dans notre suite de specs.



On peut, **si nécessaire**, faire des **tests d'intégrations** (capybara, rack::test:methods, ...) pour les vues et contrôleurs. C'est par exemple utile pour l'API qui doit avoir un comportement prédictible.

**On teste les *decorators*, *presenters*, ...** et éventuellement les classes services si un jour on se décide à y passer.

##Client
**On utilise karma**:
#### Préalables
Il faut node.js >= 0.10.x
```
#Mac OS 
brew install node

#Linux
sudo add-apt-repository ppa:chris-lea/node.js #Pour la version la plus récente
sudo apt-get update
apt-get install nodejs
```

#### Lancer
Pour installer les dépendances 
```
npm install 
```

Pour lancer les tests:
```
npm test
```
