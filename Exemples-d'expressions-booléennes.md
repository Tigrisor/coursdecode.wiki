## Opérateur logique && (et)
On utilise l'opérateur logique "et" lorsque l'on veut que deux choses soient vraies pour que le résultat de l'expression soit vrai.

```javascript
var ilsOntDeLaPate = confirm("vous avez de la pâte ?");
var ilsOntDuSucre = confirm("vous avez du sucre ?");

var ilsPeuventFaireUneCrepeAuSucre = ilsOntDeLaPate && ilsOntDuSucre;
```

## Opérateur logique || (ou)
On utilise l'opérateur logique "ou" lorsque l'on veut qu'au moins un chose sur deux soit vraie pour que le résultat de l'expression soit vrai.

```javascript
var onEstSamedi = confirm("est-ce qu'on est samedi ?");
var onEstDimanche= confirm("est-ce qu'on est dimanche ?");

var onEstLeWeekEnd = onEstSamedi || onEstDimanche;
```

## Opérateur logique ! (non)
On utilise l'opérateur logique "non" lorsque l'on veut que quelque chose soit faux pour que le résultat de l'expression soit vrai, et inversement.

```javascript
var ilABu = confirm("tu as bu ?");

var ilPeutConduire = !ilABu;
```