# M02 - Servidor HTTP bàsic

## Fitxer: `M02_servidorHTTP.js`

## Què fa

Crea un servidor HTTP que escolta al port 8888 i respon sempre amb el text "Hola Món" a qualsevol petició que rep.

## Com executar-lo

```bash
node M02_servidorHTTP.js
```

Obre el navegador a `http://localhost:8888`

## Codi rellevant

```js
const http = require("node:http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain; charset=utf-8"});
  response.write("Hola Món");
  response.end();
}).listen(8888);
```

## Conceptes

**`require("node:http")`** carrega el mòdul HTTP integrat a Node.js. És l'equivalent a importar una biblioteca.

**`http.createServer`** rep una funció que s'executarà cada cop que arribi una petició. Aquesta funció rep dos paràmetres:
- `request`: conté tota la informació de la petició (URL, capçaleres, mètode...).
- `response`: és l'objecte que s'usa per construir la resposta.

**`response.writeHead`** envia el codi d'estat HTTP i les capçaleres. El codi `200` vol dir "OK".

**`response.write`** escriu el cos de la resposta.

**`response.end`** tanca la connexió i envia tot el que s'ha escrit al client.

**`.listen(8888)`** posa el servidor a escoltar al port indicat. A partir d'aquí el procés no acaba: queda esperant peticions.

A diferència del programa M01, aquest no finalitza sol. Cal aturar-lo manualment amb `Ctrl + C`.
