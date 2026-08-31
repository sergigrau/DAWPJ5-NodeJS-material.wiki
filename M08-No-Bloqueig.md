# M08 - Processament no bloquejant

## Fitxers: `M08_indexEncaminatNoBloquejat.js`, `M08_servidorEncaminatNoBloquejat.js`, `M08_encaminadorNoBloquejat.js`, `M08_manegadorsPeticionsNoBloquejat.js`

## Què fa

Resol el problema de M07 usant `child_process.exec` per executar una ordre del sistema operatiu de manera asíncrona. El manegador `/iniciar` llança la comanda `ls -l` sense bloquejar el servidor.

## Com executar-lo

```bash
node M08_indexEncaminatNoBloquejat.js
```

- `http://localhost:8888/iniciar` → executa `ls -l` en segon pla i retorna immediatament
- `http://localhost:8888/pujar` → respon "pujar"

## Codi rellevant

```js
const exec = require('node:child_process').exec;

function iniciar(response) {
  exec('ls -l', function(error, stdout, stderr) {
    console.log('stdout: ' + stdout);
    if (error !== null) {
      console.log('exec error: ' + error);
    }
  });
  return 'proces acabat';
}
```

## Diferències respecte a M06/M07

En M08 l'encaminador passa l'objecte `response` als manegadors. Això permet que el manegador pugui enviar la resposta quan vulgui, fins i tot dins d'un callback asíncron.

```js
// M08_encaminadorNoBloquejat.js
function encaminar(manegadors, pathname, response) {
  if (typeof manegadors[pathname] === 'function') {
    return manegadors[pathname](response);  // passa response al manegador
  }
}
```

## Conceptes

**`child_process.exec`** llança una comanda del sistema operatiu en un procés fill. Node.js no espera que acabi: continua executant el codi que hi ha a continuació i cridarà el callback quan el procés fill hagi finalitzat.

Aquest és el model que Node.js usa per a totes les operacions lentes: en comptes d'esperar, es registra una funció (callback) que s'executarà quan l'operació acabi. Mentre tant, el servidor pot atendre altres peticions.
