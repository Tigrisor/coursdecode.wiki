# Exemples avec Structures Conditionnelles
## Exemples avec une seule condition
### Condition simple
Si il fait beau, je vais à la plage.
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");

if (ilFaitBeau) {
    console.log("Je vais à la plage");
}
```
### Condition avec alternative
Si il fait beau, je vais à la plage, sinon j'ai un plan B : je vais regarder une série.

Je fais soit l'un, soit l'autre.
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");

if (ilFaitBeau) {
    console.log("Je vais à la plage");
} else {
    console.log("Je vais regarder la dernière saison de Game of Thrones");
}
```

## Exemples avec plusieurs conditions
### Je peux faire plusieurs actions
Aujourd'hui, j'ai le temps, je peux faire plusieurs choses :
* Si il fait beau je vais à la plage
* Si j'ai de l'argent je vais faire du shopping
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");
var jAiDeLArgent = confirm("Est-ce j'ai de l'argent ?");

if (ilFaitBeau) {
    console.log("Je vais à la plage");
}

if (jAiDeLArgent) {
    console.log("Je vais faire du shopping");
}
```
En fonction du temps qu'il fait et du contenu de mon compte en banque il y aura les cas de figure suivants :
* Je ne ferai rien
* Je vais seulement à la plage
* Je vais seulement faire du shopping
* Je vais à la plage et faire du shopping
### Je ne peux faire qu'une seule action
Aujourd’hui, je me suis levé tard, je ne peux faire qu'une seule chose :
* Si il fait beau je vais à la plage
* Sinon
  * Si j'ai de l'argent je vais faire du shopping
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");
var jAiDeLArgent = confirm("Est-ce j'ai de l'argent ?");

if (ilFaitBeau) {
    console.log("Je vais à la plage");
} else {
    if (jAiDeLArgent) {
        console.log("Je vais faire du shopping");
    }
}
```
En fonction de la météo et de l'épaisseur de mon portefeuille, il y aura les cas de figure suivants :
* Je ne ferai rien
* Je vais seulement à la plage
* Je vais seulement faire du shopping