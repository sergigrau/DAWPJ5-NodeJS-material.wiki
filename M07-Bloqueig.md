# M07 - Processament bloquejant

## Fitxers: `M07_indexEncaminatBloquejat.js`, `M07_manegadorsPeticionsBloquejat.js`

## Què fa

Demostra el problema del codi bloquejant a Node.js. El manegador `/iniciar` atura l'execució durant 10 segons simulant una tasca lenta. Durant aquest temps, el servidor no pot atendre cap altra petició.

## Com executar-lo

```bash
node M07_indexEncaminatBloquejat.js
```

Per veure l'efecte, obre dues pestanyes del navegador al mateix temps:
- `http://localhost:8888/iniciar` (tarda 10 segons)
- `http://localhost:8888/pujar` (hauria de ser immediat, però espera que acabi `/iniciar`)

## Codi rellevant

```js
function iniciar() {
  function sleep(ms) {
    const startTime = new Date().getTime();
    while (new Date().getTime() < startTime + ms);  // atasca la CPU
  }
  sleep(10000);
  return "Hola iniciar";
}
```

## Conceptes

Node.js és **d'un sol fil** (*single-threaded*): només pot fer una cosa a la vegada. Si un manegador executa codi síncron durant molt de temps (com un bucle infinit o una operació pesada), **tota** l'aplicació queda bloquejada fins que acabi.

Això és molt diferent del que passa amb un servidor Apache tradicional, on cada petició té el seu propi fil i les peticions no s'interfereixen.

La funció `sleep` d'aquest exemple simula el pitjor cas: codi que ocupa la CPU sense parar. Operacions reals com llegir fitxers o consultar bases de dades no s'han de fer d'aquesta manera; cal usar les versions asíncrones, que és el que mostra M08.
