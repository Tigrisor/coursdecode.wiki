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
### Déclarer une variable
On **déclare** une variable à l'aide du mot-clé **var**
```javascript
var maVariable;
```
### Affecter une valeur à une variable
On **affecte** une valeur à une variable avec **=**
```javascript
maVariable = "une chaine de caractères";
```
Pour gagner du temps, on peut déclarer une variable et lui affecter une valeur en une seule ligne au lieu de deux :
```javascript
var maVariable = "une chaine de caractères";
```
## Les expressions
Une **expression** est un morceau de code qui produit une **valeur**.  
On crée une expression en combinant des **variables**, des **valeurs** et des **opérateurs**.  
Toute expression produit une **valeur** et correspond à un certain **type**.  
Le calcul de la valeur d'une expression s'appelle **l'évaluation**.  
Lors de l'évaluation d'une expression, les variables sont remplacées par leur valeur.
### Expression numérique
On peut utiliser les opérateurs suivants :

|Opérateur|Action|
|---|---|
|+   |addition  |
|-   |soustraction   |
|*   |multiplication   |
|/   |division   |
|%   |modulo (reste de la division entière)   |

Voilà une expression qui, une fois évaluée va produire une valeur numérique, 13.
Cette expression combine une variable, des valeurs et des opérateurs.
```javascript
var a = 3;
a+2*5;
```
Si on ajoute des parenthèses, le programme calculera d'abord ce qui se trouve entre les parenthèses.
l'expression produira maintenant la valeur 25.
```javascript
var a = 3;
(a+2)*5;
```
### Expression produisant une chaîne de caractère

On peut utiliser l'opérateur suivant :

|Opérateur|Action|
|---|---|
|+   |concaténation  |

Cette expression produit une valeur qui est une chaîne de caractère : "abracadabra"
```javascript
var a = "abra";
a+"cadabra";
```
### Expression booléenne
On peut utiliser les opérateurs suivants :

|Opérateur|Action|
|---|---|
|>   |supérieur|
|<   |inférieur|
|>=   |supérieur ou égal|
|<=  |inférieur ou égal   |
|===   |égal   |
|!==   |différent   |
|&&   |et|
|&#124;&#124;   |ou|
|! |non|

Voici une expression qui produit la valeur booléenne true
```javascript
var ageDuCapitaine = 26;
var ilFaitBeau = true;
var aujourdhui = "lundi";

ageDuCapitaine < 35 && ilFaitBeau || aujourdhui==="dimanche";
```
[[Exemples|Exemples d'expressions booléennes]]  
[[Exercices|Exercices sur les expressions booléennes]]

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
[[Exercices|Exercices sur les structures conditionnelles]]

### Le switch

Lorsqu'on veux exécuter du code selon la valeur d'une expression. 
Ne fonctionne qu'avec des égalités.

```javascript
switch (expression) {
case valeur1:
    // instructions exécutées quand expression vaut valeur1
    break;
case valeur2:
    // instructions exécutées quand expression vaut valeur2
    break;
...
default:
    // instructions exécutées quand aucune des valeurs ne correspond
}
```

## Les boucles
### La boucle while
Pour exécuter du code tant qu'une condition est vraie.
```javascript
while (condition) {
    // instructions exécutées tant que la condition est vérifiée
}
```

### La boucle for
Lorsqu'on veut exécuter du code un nombre de fois déterminé.
```javascript
for (initialisation; condition; étape) {
    // instruction executées tant que la condition est vérifiée
}
```
[[Exemples de boucles|Exemples de boucles]]  
