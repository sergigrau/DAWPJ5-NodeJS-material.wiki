# M10 - Connexió bàsica amb MongoDB

## Fitxers: `M10_indexMongoDB.js`, `M10_servidorMongoDB.js`

## Prerequisits

Cal tenir MongoDB en execució localment al port 27017:

```bash
mongod
```

## Què fa

Connecta amb una base de dades MongoDB local, afegeix dos documents a la col·lecció `usuaris`, els consulta i finalment els esborra. Les operacions s'executen en seqüència gràcies a `async/await`.

## Com executar-lo

```bash
node M10_indexMongoDB.js
```

Les operacions es mostren per consola. El servidor HTTP queda actiu al port 8888.

## Codi rellevant

```js
const { MongoClient } = require("mongodb");
const cadenaConnexio = "mongodb://127.0.0.1:27017/daw2";

async function afegirDocuments(db) {
  await db.collection("usuaris").insertOne({ "nom": "sergi", "anys": 45 });
  await db.collection("usuaris").insertOne({ "nom": "joan",  "anys": 30 });
}

async function consultarDocument(db) {
  const results = await db.collection("usuaris").find({ "nom": "sergi" }).toArray();
  results.forEach((doc) => console.log(`nom ${doc.nom} i anys ${doc.anys}`));
}

async function esborrarTotsDocuments(db) {
  await db.collection("usuaris").deleteMany({});
}

async function run() {
  const client = new MongoClient(cadenaConnexio);
  try {
    await client.connect();
    const db = client.db("daw2");
    await afegirDocuments(db);
    await consultarDocument(db);
    await esborrarTotsDocuments(db);
  } finally {
    await client.close();
  }
}
```

## Conceptes

**`MongoClient`** és la classe principal del driver oficial de MongoDB per a Node.js. Es connecta al servidor de MongoDB amb la cadena de connexió.

**`async/await`** permet escriure codi asíncron de manera seqüencial i llegible. Cada `await` espera que l'operació acabi abans de continuar, sense bloquejar el fil principal de Node.js.

**`try/finally`** assegura que la connexió es tancarà sempre, fins i tot si hi ha un error durant les operacions.

**`db.collection('usuaris')`** retorna una referència a la col·lecció. Si no existeix, MongoDB la crea automàticament en inserir el primer document.

Les operacions principals del CRUD:
| Operació | Mètode |
|----------|--------|
| Crear | `insertOne(document)` |
| Llegir | `find(filtre).toArray()` |
| Actualitzar | `updateOne(filtre, canvis)` |
| Esborrar | `deleteMany(filtre)` |
