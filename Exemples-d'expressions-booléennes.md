## Opérateur logique && (et)
On utilise l'opérateur logique "et" lorsque l'on veut que deux choses soient vraies pour que le résultat de l'expression soit vrai.

```javascript
var jaiDuRhum= confirm("Est-ce que j'ai du rhum ?");
var jaiDuCoca= confirm("Est-ce que j'ai du coca ?");

// je peux faire un rhum-coca si j'ai du rhum et si j'ai du coca
var jePeuxFaireUnRhumCoca = jaiDuRhum && jaiDuCoca;
```

## Opérateur logique || (ou)
On utilise l'opérateur logique "ou" lorsque l'on veut qu'au moins une chose sur deux soit vraie pour que le résultat de l'expression soit vrai.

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