# M04 - Anàlisi de la URL de la petició

## Fitxers: `M04_index.js`, `M04_servidorMillorat.js`

## Què fa

El servidor desglossa la URL de cada petició i mostra per separat el camí (`pathname`) i els paràmetres de la consulta (`search`). El codi s'ha separat en dos fitxers: l'índex que arrenca el servidor, i el mòdul del servidor.

## Com executar-lo

```bash
node M04_index.js
```

Prova URLs com:
- `http://localhost:8888/pagina?parametre=valor`
- `http://localhost:8888/productes?parametre=ordinador`

## Codi rellevant

```js
// M04_index.js
const server = require("./M04_servidorMillorat");
server.iniciar();
```

```js
// M04_servidorMillorat.js
function iniciar() {
  function onRequest(req, res) {
    const reqUrl = new URL(req.url, 'http://' + req.headers.host + '/');
    console.log("Petició per a " + reqUrl.pathname + " rebuda.");
    res.writeHead(200, {"Content-Type": "text/plain; charset=utf-8"});
    res.write('camí: ' + reqUrl.pathname + '\n');
    res.write('consulta: ' + reqUrl.search + '\n');
    res.write('parametre: ' + reqUrl.searchParams.get('parametre') + '\n');
    res.end();
  }
  http.createServer(onRequest).listen(8888);
}

exports.iniciar = iniciar;
```

## Conceptes

**`new URL(req.url, base)`** analitza la URL de la petició. El segon argument és la base necessària per construir una URL absoluta, ja que `req.url` només conté el camí relatiu (per exemple, `/pagina?parametre=valor`).

**`reqUrl.pathname`** retorna el camí sense els paràmetres: `/pagina`.

**`reqUrl.search`** retorna la cadena de consulta sencera: `?parametre=valor`.

**`reqUrl.searchParams.get('parametre')`** retorna el valor del paràmetre concret `parametre`.

**`exports.iniciar`** fa que la funció `iniciar` sigui accessible des d'altres fitxers. Així `M04_index.js` pot cridar `server.iniciar()` després d'haver carregat el mòdul amb `require`.

Separar el fitxer d'entrada (`index`) del mòdul del servidor és un bon hàbit: el fitxer d'entrada és mínim i el servidor és independent i reutilitzable.
