# Intéragir avec l'utilisateur
## Afficher quelque chose
Pour afficher quelque chose dans la console :
```javascript
console.log("Bonjour");
```
Pour afficher quelque chose dans une fenêtre :
```javascript
alert("Bonjour");
```
## Demander une information écrite
Pour demander quelque chose que l'utilisateur devra taper :
```javascript
var reponse = prompt("Quel est ton nom ?");
```
### Parlons du résultat retourné par prompt
prompt rend toujours en résultat **une chaîne de caractère**. Si à la question "Quel est ton nom ?" l'utilisateur répond Pierre-Kevin, dans la variable reponse il y aura :
```javascript
"Pierre-Kevin"
```
c'est une chaîne de caractère.

Si maintenant je change la question pour demander l'age
```javascript
var reponse = prompt("Quel est ton age ?");
```
et que l'utilisateur répond 42, dans la variable réponse il y aura :
```javascript
"42"
```
c'est aussi une chaîne de caractère. Même si elle contient uniquement des chiffres.
### Ok, prompt rend une chaîne de caractère. Et alors ?
Si on demande des valeurs numériques à l'utilisateur pour faire des calculs ou des comparaison avec d'autres nombres, il faut absolument les convertir en nombre d'abord.

Dans cet exemple, je demande combien de bonbons a Jean-Guillaume, puis je demande combien de bonbons a Annie-Claude. Enfin je calcule le total et je l'affiche.
```javascript
var nbBonbonsJeanGuillaume = prompt("Combien Jean-Guillaume a de bonbons ?");
var nbBonbonsAnnieClaude = prompt("Combien Annie-Claude a de bonbons ?");
// je calcule le total
var totalBonbons = nbBonbonsJeanGuillaume + nbBonbonsAnnieClaude;
// j'affiche le total
console.log(totalBonbons);
```
Si l'utilisateur répond que Jean-Guillaume a 2 bonbons et que Annie-Claude a 1 bonbon, le programme affichera 21 et non pas 3.
Nous avons utilisé l'opérateur + avec deux chaînes de caractères "2" et "1". le programme a donc concaténé (collé) les deux chaines.

Pour que le programme fonctionne, il faut d'abord convertir le résultat rendu par prompt en nombre à l'aide de **Number**.
```javascript
var nbBonbonsJeanGuillaume = Number(prompt("Combien Jean-Guillaume a de bonbons ?"));
var nbBonbonsAnnieClaude = Number(prompt("Combien Annie-Claude a de bonbons ?"));
// je calcule le total
var totalBonbons = nbBonbonsJeanGuillaume + nbBonbonsAnnieClaude;
// j'affiche le total
console.log(totalBonbons);
```
Cette fois j'utilise + avec deux nombres, mon programme fait donc la somme des deux nombres.

Autre exemple, dans ce programme je demande à l'utilisateur l'heure qu'il est. Si il est 12 heures je le préviens qu'il est l'heure du déjeuner.
```javascript
var heure = prompt("Quel heure est-il ?");

if (heure === 12) {
    console.log("Manger ! Manger ! MANGER !!!!");
}
```
Même si l'utilisateur répond 12, le message ne s'affichera pas car dans la variable heure il y a :
```javascript
"12"
```
Quand le programme va comparer "12" et 12 il va décider que les deux valeurs ne sont pas égales et il aura raison.

Pour que le programme fonctionne il faut d'abord convertir la réponse de l'utilisateur en nombre
```javascript
var heure = Number(prompt("Quel heure est-il ?"));

if (heure === 12) {
    console.log("Manger ! Manger ! MANGER !!!!");
}
```

## Poser une question "oui ou non"
Pour poser une question à l'utilisateur, à laquelle il pourra répondre par oui ou par non, on utilise **confirm**

```javascript
var utilisateurAimeChats = confirm("tu aimes les chats ?");

if (utilisateurAimeChats) {
    console.log("Alors, voici un chat !");
    console.log("\n\\    /\\\n )  ( ')\n(  /  )\n \\(__)|");
}
```
confirm rend une valeur de type booléen :

* Si l'utilisateur clique sur **OK**, dans la variable utilisateurAimeChats il y aura
```javascript
true
```
La confition dans le if sera vraie et on affichera un chat a l'utilisateur.

* Si l'utilisateur clique sur **Annuler**, dans la variable utilisateurAimeChats il y aura :
```javascript
false
```
La confition dans le if sera fausse, on affichera rien du tout.

