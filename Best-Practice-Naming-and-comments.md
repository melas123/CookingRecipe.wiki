Naming
========

- **On utilise toujours un nommage le plus transparent possible**: le nom de la méthode doit permettre de comprendre ce qu'elle fait.
    - Si c'est une action, on utilise un verbe d'action : `def reset_password; ...; end`
    - Si c'est une méthode qui renvoie un résultat, son nom doit exprimer ce résultat (un peu comme si c'était *une propriété* pour les adeptes de Pascal, C#, ...) : `def state; ...; end`

- **On évite de mettre des mots inutiles**. La lecture du code doit être comme la lecture d'un roman : un objet ou un classe, fait ou subit une action, ou a un attribut / une propriété
    - `@technician.reset_password`
    - `@declarative.state`

- **On essaie d'utiliser des hashs comme arguments des méthodes**. Ainsi l'appel d'une méthode est **auto-documenté**. Pas besoin d'aller voir la méthode pour savoir à quoi correspond tel ou tel paramètre
    - `@trace.add_segment from: {x: ..., y: ...}, to: {x: ..., y: ...}`



Syntaxes
===========

### Général

- Longueur des lignes : on essaie de respecter une longueur maxi entre 80 et 100 caractères, dans la mesure du possible. 
- On indente le source avec 2 espaces (convention Ruby)
- Pour faciliter la relecture du code, on utilise un espace à l'intérieur des parenthèses / accolades / crochets : `( contenu )`, `{ contenu }`, `[ contenu ]`


### CoffeeScript

- Nommage : 
    - Utiliser `camelCase` pour les objets et méthodes
    - Utiliser `PascalCase` pour les contrôleurs, directives, services, etc.
- Underscorejs : lorsque c'est possible (càd dans 95% des cas), on utilise la notation objet de underscore : ``_( myCollection ).map( ... )``.

### CSS/SASS

- Sauf cas exceptionnel, on n'utilise aucun style en ligne : pas de `%html{ style: 'border: 1px solid red' }` !
- Sélecteurs : 
    - On s'appuie principalement sur l'utilisation de classes
    - On évite d'appliquer des styles directement à des tags HTML. De même, on évite les règles du type `tr.my-row-class`, auquel on préfèrera `.my-row-class`
    - On évite les sélecteurs sur-qualifiés du type `#controleur #content .my-table .my-row .my-cell` **s'ils ne se justifient pas**  
- Nommage : 
    - IDs délimités par des underscores : `#my_id`
    - Classes délimitées par des tirets : `.my-class`

### HAML

- Pour utiliser une directive AngularJS, on utilise underscore comme séparateur : `%my_funky_directive`, `%ng_include`
- Si on a une seule directive dans le html, on  utilise `%div{ ng_class: '...' }`
- Si on a plusieurs, on  utilise `%div{ ng: { class: '...', repeat: '...', show: '...' }}`
- Dans le cas des colonnes Bootstrap, on fait en sorte de toujours atteindre une somme de 12 colonnes. 
  - OK: `.col-md-10` et `col-md-2` (12 colonnes)
  - OK: `.col-md-5` et `.col-md-5.col-md-offset-2` (12 colonnes avec le offset)
  - Pas bon: `.col-md-5` et `.col-md-2` (7 colonnes)
  - Pas bon: `.coll-md-10` et  `.col-md-5` (15 colonnes)

### Ruby

- Hash: on utilise la syntaxe Ruby 1.9 `clef: "valeur"`
- **On suit les conventions Ruby et Rails** :
    - `CONSTANTE`
    - `Classe`
    - `methode_ou_attribut`


Comments
========
- **Ne pas commenter**. Dans la mesure du raisonnable.

- **Toujours préférer un bon nommage a un commentaire extensif.** Si le nommage est bon et que les méthodes sont suffisamment unitaires, on a normalement pas besoin de commentaires du tout !

- **Commenter lorsque dans un algo il y a un passage complexe**

... et bien faire des commits unitaires, eux, très bien commentés !