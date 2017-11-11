## Opérateur logique && (et)
On utilise l'opérateur logique "et" lorsque l'on veut que deux choses soient vraies pour que le résultat de l'expression soit vrai.

```javascript
var ilsOntDeLaPate = confirm("vous avez de la pâte ?");
var ilsOntDuSucre = confirm("vous avez du sucre ?");

// ils peuvent faire une crêpe au sucre si ils ont de la pâte et si ils ont du sucre
var ilsPeuventFaireUneCrepeAuSucre = ilsOntDeLaPate && ilsOntDuSucre;
```

## Opérateur logique || (ou)
On utilise l'opérateur logique "ou" lorsque l'on veut qu'au moins un chose sur deux soit vraie pour que le résultat de l'expression soit vrai.

```javascript
var onEstSamedi = confirm("est-ce qu'on est samedi ?");
var onEstDimanche= confirm("est-ce qu'on est dimanche ?");

// Nous sommes le week end si nous sommes samedi ou si nous sommes dimanche
var onEstLeWeekEnd = onEstSamedi || onEstDimanche;
```

## Opérateur logique ! (non)
On utilise l'opérateur logique "non" lorsque l'on veut que quelque chose soit faux pour que le résultat de l'expression soit vrai, et inversement.

```javascript
var elleABu = confirm("tu as bu ?");

// elle peut conduit si elle n'a pas bu
var ellePeutConduire = !elleABu;
```