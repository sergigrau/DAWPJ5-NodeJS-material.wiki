# M03 - Servidor HTTP amb funció refactoritzada

## Fitxer: `M03_servidorHTTP_esdeveniment.js`

## Què fa

Fa el mateix que M02 però la funció que gestiona les peticions ja no és anònima: s'ha extret i se li ha donat el nom `onRequest`. A més, escriu per consola quan arriba una petició.

## Com executar-lo

```bash
node M03_servidorHTTP_esdeveniment.js
```

Obre el navegador a `http://localhost:8888`. Fixa't que al terminal apareixerà el missatge "Petició Rebuda." cada cop que el navegador faci una petició, inclòs el favicon.

## Codi rellevant

```js
function onRequest(request, response) {
  console.log("Petició Rebuda.");
  response.writeHead(200, {"Content-Type": "text/plain; charset=utf-8"});
  response.write("Hola Món 2");
  response.end();
}

http.createServer(onRequest).listen(8888);
```

## Conceptes

Extreure la funció de gestió de peticions és bona pràctica: el codi és més llegible i la funció es pot reutilitzar o provar per separat.

Quan obres una URL al navegador, sovint es fan dues peticions: una per a la pàgina i una altra per al favicon (`/favicon.ico`). Per això veuràs el missatge dues vegades a la consola.

Node.js treballa amb el model d'**esdeveniments**: `onRequest` és un callback que Node.js cridarà cada vegada que arribi una petició nova. El codi no espera activament, simplement registra la funció i Node.js s'encarrega de cridar-la quan cal.
