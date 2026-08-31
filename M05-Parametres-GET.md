# M05 - Paràmetres GET

## Fitxers: `M05_indexGET.js`, `M05_servidorMilloratGET.js`

## Què fa

Amplia M04 per iterar sobre tots els paràmetres de la petició GET, siguin quants siguin, en comptes de llegir-ne un de concret.

## Com executar-lo

```bash
node M05_indexGET.js
```

Prova URLs com:
- `http://localhost:8888/?nom=anna&edat=25&ciutat=barcelona`

La resposta mostrarà cada paràmetre i el seu valor en línies separades.

## Codi rellevant

```js
const consulta = reqUrl.searchParams;

consulta.forEach(function(valor, clau) {
  res.write('parametre: ' + clau + '\n');
  res.write('valor: ' + valor + '\n');
});
```

## Conceptes

**`reqUrl.searchParams`** retorna un objecte de tipus `URLSearchParams` que representa tots els paràmetres de la consulta.

**`forEach`** permet recórrer tots els parells clau-valor sense saber d'entrada quants n'hi ha ni com es diuen. La funció callback rep primer el valor i després la clau (és a dir, en ordre invers al que potser s'esperaria).

Comparant amb M04, la diferència clau és que allà es demanava un paràmetre concret per nom (`searchParams.get('parametre')`), mentre que aquí es processen tots els paràmetres dinàmicament.
