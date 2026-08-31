# M06 - Encaminament de peticions

## Fitxers: `M06_indexEncaminat.js`, `M06_servidorEncaminat.js`, `M06_encaminador.js`, `M06_manegadorsPeticions.js`

## Què fa

Introdueix el concepte d'encaminament: cada URL es dirigeix a una funció diferent. El codi es divideix en quatre responsabilitats ben separades.

## Com executar-lo

```bash
node M06_indexEncaminat.js
```

Prova:
- `http://localhost:8888/iniciar` → respon "Hola iniciar"
- `http://localhost:8888/pujar` → respon "Hola pujar"
- `http://localhost:8888/altracosa` → respon "404 Not found"

## Estructura del codi

| Fitxer | Responsabilitat |
|--------|----------------|
| `M06_indexEncaminat.js` | Punt d'entrada: crea les associacions ruta → funció i arrenca el servidor |
| `M06_servidorEncaminat.js` | Gestiona les connexions HTTP i crida l'encaminador |
| `M06_encaminador.js` | Decideix quina funció cal cridar segons el camí |
| `M06_manegadorsPeticions.js` | Conté les funcions que generen cada resposta |

## Codi rellevant

```js
// M06_indexEncaminat.js
const manegadors = {};
manegadors["/iniciar"] = manegadorPeticions.iniciar;
manegadors["/pujar"]   = manegadorPeticions.pujar;
server.iniciar(encaminador.encaminar, manegadors);
```

```js
// M06_encaminador.js
function encaminar(manegadorPeticions, pathname) {
  if (typeof manegadorPeticions[pathname] === 'function') {
    return manegadorPeticions[pathname]();
  } else {
    return "404 Not found";
  }
}
```

```js
// M06_manegadorsPeticions.js
function iniciar() {
  return "Hola iniciar";
}
function pujar() {
  return "Hola pujar";
}
```

## Conceptes

L'objecte `manegadors` fa de taula de rutes: associa cada camí amb la funció que l'ha de gestionar. Quan arriba una petició, l'encaminador busca si existeix una funció per a aquell camí.

**`typeof manegadorPeticions[pathname] === 'function'`** comprova que existeix una funció associada abans de cridar-la, evitant errors si el camí no existeix.

Aquesta arquitectura és la base del que frameworks com Express.js automatitzen i amplien.
