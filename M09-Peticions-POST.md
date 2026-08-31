# M09 - Peticions POST

## Fitxers: `M09_indexEncaminatPOST.js`, `M09_servidorEncaminatPOST.js`, `M09_encaminadorPOST.js`, `M09_manegadorsPeticionsPOST.js`

## Què fa

Afegeix suport per a peticions POST. El servidor mostra un formulari HTML a `/iniciar` i processa les dades enviades a `/pujar`.

## Com executar-lo

```bash
node M09_indexEncaminatPOST.js
```

1. Obre `http://localhost:8888/iniciar`
2. Escriu text a l'àrea de text i prem "Submit text"
3. El servidor mostrarà el text enviat

## Codi rellevant

```js
// M09_servidorEncaminatPOST.js - recull les dades POST fragment a fragment
function onRequest(request, response) {
  let dataPosteada = "";
  const pathname = new URL(request.url, 'http://' + request.headers.host).pathname;

  request.setEncoding("utf8");

  request.on("data", function(trozoPosteado) {
    dataPosteada += trozoPosteado;
  });

  request.on("end", function() {
    encaminar(manegadorPeticions, pathname, response, dataPosteada);
  });
}
```

```js
// M09_manegadorsPeticionsPOST.js - processa les dades rebudes
function pujar(response, dataPosteada) {
  response.writeHead(200, {"Content-Type": "text/html"});
  response.write("Text enviat: " + new URLSearchParams(dataPosteada).get("text"));
  response.end();
}
```

## Conceptes

A HTTP, el cos d'una petició POST arriba en fragments (*chunks*). Per això el servidor escolta dos esdeveniments:

- **`"data"`**: s'activa cada cop que arriba un fragment de dades. Es va acumulant a `dataPosteada`.
- **`"end"`**: s'activa quan han arribat tots els fragments. Aquí és on es processen les dades i es crida l'encaminador.

**`new URLSearchParams(dataPosteada).get("text")`** descodifica la cadena de dades del formulari (en format `text=hola+mon&altre=valor`) i extreu el valor del camp `text`. Substitueix l'antic mòdul `querystring`, que estava deprecat.

L'encaminador d'aquest mòdul rep un quart paràmetre, `postData`, que passa les dades del cos al manegador corresponent.
