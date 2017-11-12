## Opérateur logique && (et)
On utilise l'opérateur logique "et" lorsque l'on veut que deux choses soient vraies pour que le résultat de l'expression soit vrai.

```javascript
var jaiDuRhum= confirm("Est-ce que j'ai du rhum ?");
var jaiDuCoca= confirm("Est-ce que j'ai du coca ?");

// je peux faire un rhum-coca si j'ai du rhum et si j'ai du coca
var jePeuxFaireUnRhumCoca = jaiDuRhum && jaiDuCoca;
```
![rhum-coca](https://cdn.narcity.com/uploads/267799_88e0cda7ebb4e86de68cea12ad26c3908214eea9.jpg)

## Opérateur logique || (ou)
On utilise l'opérateur logique "ou" lorsque l'on veut qu'au moins une chose sur deux soit vraie pour que le résultat de l'expression soit vrai.

```javascript
var onEstSamedi = confirm("est-ce qu'on est samedi ?");
var onEstDimanche= confirm("est-ce qu'on est dimanche ?");

// Nous sommes le week end si nous sommes samedi ou si nous sommes dimanche
var onEstLeWeekEnd = onEstSamedi || onEstDimanche;
```
![weekend](https://media.giphy.com/media/nWJ9NfT1PXhSM/giphy.gif)

## Opérateur logique ! (non)
On utilise l'opérateur logique "non" lorsque l'on veut que quelque chose soit faux pour que le résultat de l'expression soit vrai, et inversement.

```javascript
var elleABu = confirm("tu as bu ?");

// elle peut conduit si elle n'a PAS bu
var ellePeutConduire = !elleABu;
```

![drunk](https://media.giphy.com/media/EBVUqfN1ahGeY/giphy.gif)