### Cours de code
## Les commentaires
Les commentaires servent a écrire des informations dans le code.
Ils ne sont pas "lus" lors de l'exécution du programme.
On peut aussi commenter du code lorsqu'on ne veut pas qu'il soit exécuté par le programme.
### Commenter une ligne
Pour commenter une ligne, on place un double slash **//** au début
```javascript
//ceci est une information importante pour comprendre mon code
```
```javascript
//console.log("coucou");
```
### Commenter plusieurs lignes
Pour commenter plusieurs lignes, on place un slash-étoile **/*** au début et un étoile-slash a la fin ***/**
```javascript
/*
ceci est une information importante pour comprendre mon code
elle est tellement longue qu'elle prend plusieurs lignes
*/
```
```javascript
/*
console.log("coucou");
console.log("beau gosse");
*/
```
## Les valeurs
### Chaines de caractères (aussi appelées String)
il s'agit de texte délimité par des guillemets
```javascript
"une chaine de caractères"
```
on peut aussi les délimiter avec des apostrophes, cela revient au même
```javascript
'une chaine de caractères'
```
### Nombres
Par exemple un nombre entier :
```javascript
42
```
un nombre avec une virgule :
```javascript
3.14
```
un nombre négatif :
```javascript
-2
```
### Booléenne
il n'existe que deux valeurs booléennes différentes :
* soit vrai
```javascript
true
```
* soit faux
```javascript
false
```
## Variables
### Initialiser une variable
On déclare une variable à l'aide du mot-clé **var**
```javascript
var maVariable;
```
### Affecter une valeur à une variable
On affecte une valeur à une variable avec **=**
```javascript
maVariable = "une chaine de caractères";
```
Pour gagner du temps, on peut déclarer une variable et lui affecter une valeur en une seule ligne au lieu de deux :
```javascript
var maVariable = "une chaine de caractères";
```
## Structures conditionelles (if, else, switch)
### Condition simple
Si la condition entre parenthèse est vraie, on exécute le code qui se trouve entre les accolades après le if.

Si la condition est fausse, on n'exécute pas le code qui se trouve entre les accolades après le if.
```javascript
if (condition) {
    console.log("La condition est vraie");
}
```
### Condition avec alternative
Si la condition entre parenthèse est vraie, on exécute le code qui se trouve entre les accolades après le if.

Si la condition est fausse
* on n'exécute pas le code qui se trouve entre les accolades après le if
* on exécute le code qui se trouve entre les accolades après le else
```javascript
if (condition) {
    console.log("La condition est vraie");
} else {
    console.log("La condition est fausse");
}
```
un else ne peut pas exister tout seul sans if.

[[Exemples|Exemples Structures Conditionnelles]]
### switch