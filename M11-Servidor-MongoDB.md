# M11 - Servidor HTTP amb MongoDB

## Fitxers: `M11_indexMongoDB.js`, `M11_servidorMongoDB.js`, `M11_mongoDB.html`

## Prerequisits

Cal tenir MongoDB en execució localment al port 27017.

## Què fa

Combina un servidor HTTP amb MongoDB per oferir una petita aplicació web que permet desar noms a la base de dades i consultar-los. Serveix una pàgina HTML amb un formulari i respon a dues rutes d'API.

## Com executar-lo

```bash
node M11_indexMongoDB.js
```

## Rutes disponibles

| Ruta | Mètode | Descripció |
|------|--------|------------|
| `/inici` | GET | Mostra el formulari HTML (`M11_mongoDB.html`) |
| `/desa?nom=valor` | GET | Desa el nom a MongoDB |
| `/consulta` | GET | Retorna tots els usuaris en format JSON |

## Codi rellevant

```js
// Servir el fitxer HTML
if (ruta == '/inici') {
  fs.readFile('./M11_mongoDB.html', function(err, sortida) {
    response.writeHead(200, {"Content-Type": "text/html; charset=utf-8"});
    response.write(sortida);
    response.end();
  });
}

// Desar un document a MongoDB
else if (ruta == '/desa') {
  async function run() {
    await client.connect();
    const db = client.db('daw2');
    await crud.afegirDocument({ "nom": reqUrl.searchParams.get('nom') }, db);
    await client.close();
  }
  run().catch(console.dir);
}

// Retornar tots els documents en JSON
else if (ruta == '/consulta') {
  async function run() {
    await client.connect();
    const db = client.db('daw2');
    const usuaris = await crud.consultarDocuments(db);
    response.write(JSON.stringify(usuaris));
    response.end();
    await client.close();
  }
  run().catch(console.dir);
}
```

## Conceptes

**`fs.readFile`** llegeix un fitxer del disc de manera asíncrona. Quan acaba, crida el callback amb el contingut. Així el servidor no es bloqueja mentre llegeix.

**`JSON.stringify`** converteix un array d'objectes JavaScript a text JSON per enviar-lo al client. Aquesta és la base de qualsevol API REST.

**`crud`** és un objecte que agrupa les operacions de base de dades (`afegirDocument`, `consultarDocuments`, etc.), separant la lògica d'accés a dades de la lògica del servidor. Aquest és el primer pas cap al patró DAO que es veu a M12.

El servidor crea el `MongoClient` una sola vegada i el reutilitza per a totes les peticions, en comptes de crear una connexió nova cada cop.
