1. All Js controller name must have the folowing regular expression:
namecontroleur_controller.coffee
2. Function name or variable:
First caracter should be lower case 
  Exemple : openModalRecipe = -> 
            recipeIngredients = []
  and then each following word begins with a capital letter.
3. Don't forget making space in tag parameters
  %input{ type: "number" }
4. Don't forget making space in function parameters
  addRecipe = ( recipe ) ->
5. Don't use converter on line(js to coffee or html to haml) because it doesn't respect our coding convention.
 result of converter : %input{:type => "button"}
 instead of %input{ type: "button" }
6. Use clear var name 
exp %div{ ng_repeat: recipe in recipes }
instead of %div{ ng_repeat: r in recipes }