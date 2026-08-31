# M12 - Patró Data Access Object (DAO)

## Fitxers: `M12_indexDAO.js`, `M12_servidorDAO.js`

## Què fa

Aplica el patró de disseny **DAO** (*Data Access Object*). L'objectiu és separar completament la lògica de negoci de la tecnologia concreta d'emmagatzematge (MongoDB, MySQL, fitxers...). El codi que fa servir les dades no sap ni li importa on s'emmagatzemen.

## Com executar-lo

```bash
node M12_indexDAO.js
```

Obre `http://localhost:8888` i observa la consola.

## Codi rellevant

```js
// Classe base que defineix el contracte (interfície)
class EmpleatDAO {
  esborrarEmpleat(codi) {}
  crearEmpleat(empleat)  {}
  llegirEmpleat(codi)    {}
  llegirTotsEmpleats()   {}
}

// Implementació per a MongoDB
class EmpleatDAOImpl extends EmpleatDAO {
  crearEmpleat(empleat) {
    console.log('crear empleat');
    return { nom: 'sergi' };
  }
  llegirTotsEmpleats() {
    console.log('llegir tots empleats');
  }
}

// Implementació per a MySQL
class EmpleatDAOImplMySQL extends EmpleatDAO {
  crearEmpleat(empleat) {
    console.log('MYSQL crear empleat');
    return { nom: 'sergi' };
  }
  llegirTotsEmpleats() {
    console.log('MYSQLllegir tots empleats');
  }
}

// Funció factoria: decideix quina implementació usar
function crearEmpleatDAO()      { return new EmpleatDAOImpl(); }
function crearEmpleatDAOMySQL() { return new EmpleatDAOImplMySQL(); }
```

```js
// El servidor usa el DAO sense saber quina base de dades hi ha darrere
empleatDAO = crearEmpleatDAOMySQL();
let empleat = empleatDAO.crearEmpleat();
empleatDAO.llegirTotsEmpleats();
```

## Conceptes

El patró DAO separa el codi en dues capes:

- **Capa de negoci**: sap *què* cal fer (crear un empleat, llegir-los tots...).
- **Capa d'accés a dades**: sap *com* fer-ho amb una tecnologia concreta (MongoDB, MySQL...).

La **classe base `EmpleatDAO`** defineix les operacions disponibles (el contracte). Les subclasses implementen aquestes operacions per a cada tecnologia.

La **funció factoria** (`crearEmpleatDAO`, `crearEmpleatDAOMySQL`) és l'únic lloc on es decideix quina implementació usar. Si es vol canviar de MySQL a MongoDB, només cal canviar la crida a la factoria; la resta del codi no canvia.

Aquest patró facilita molt les proves (*testing*): es pot crear una implementació falsa (`EmpleatDAOMock`) que no accedeixi a cap base de dades real durant els tests.
