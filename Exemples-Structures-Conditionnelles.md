# Exemples avec Structures Conditionnelles
## Exemples avec une seule condition
### Condition simple
Si il fait beau, je vais me promener.
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");

if (ilFaitBeau) {
    console.log("Je vais me promener");
}
```
### Condition avec alternative
Si il fait beau, je vais me promener, sinon j'ai un plan B : je vais regarder une série.

Je fais soit l'un, soit l'autre.
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");

if (ilFaitBeau) {
    console.log("Je vais me promener");
} else {
    console.log("Je vais regarder la dernière saison de Game of Thrones");
}
```

## Exemples avec plusieurs conditions
### Je peux faire plusieurs actions
Aujourd'hui, j'ai le temps, je peux faire plusieurs choses :
* Si il fait beau je vais me promener
* Si j'ai de l'argent je vais faire du shopping

En fonction du temps qu'il fait et du contenu de mon compte en banque il y aura les cas de figure suivants :
* Je ne ferai rien
* Je vais seulement me promener
* Je vais seulement faire du shopping
* Je vais me promener et faire du shopping
```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");
var jAiDeLArgent = confirm("Est-ce j'ai de l'argent ?");

if (ilFaitBeau) {
    console.log("Je vais me promener");
}

if (jAiDeLArgent) {
    console.log("Je vais faire du shopping");
}
```
### Je ne peux faire qu'une seule action
Aujourd’hui, je me suis levé tard, je ne peux faire qu'une seule chose :
* Si il fait beau je vais me promener
* Sinon
  * Si j'ai de l'argent je vais faire du shopping

En fonction de la météo et de l'épaisseur de mon porte feuille, il y aura les cas de figure suivants :
* Je ne ferai rien
* Je vais seulement me promener
* Je vais seulement faire du shopping

```javascript
var ilFaitBeau = confirm("Est-ce qu'il fait beau aujourd'hui ?");
var jAiDeLArgent = confirm("Est-ce j'ai de l'argent ?");

if (ilFaitBeau) {
    console.log("Je vais me promener");
} else {
    if (jAiDeLArgent) {
        console.log("Je vais faire du shopping");
    }
}
```