## Metamask
Metamask es una billetera de cryptocoins que funciona como extensión de navegador. Se puede descargar aquí: [Metamask](https://metamask.io/)

## Exportar la private key de nuestro geth (nodo local)

Lo primero es ubicarnos en la carpeta que contiene el node1, eth en nuestro caso
```bash
cd eth
```
Luego hay que crear un script de node.js utilizando la libreria keythereum

```bash
npm install keythereum
```
Crear un archivo llamado export.js
```javascript
var keyth=require('keythereum')

var keyobj=keyth.importFromFile(process.argv[2],'node1')

var privateKey=keyth.recover(process.argv[3],keyobj) //this takes a few seconds to finish

console.log(privateKey.toString('hex'))
```

Llamar por consola con node
```bash
node export.js <TU_ADDRESS> <TU_PASSWORD>
```
Una vez ejecutado, obtendrás la private key de la cuenta de tu nodo. Tendrás que importar la misma en Metamask
[[https://github.com/lopezoscar/curso-blockchain/blob/master/wiki_images/metamask_import_1.png|alt=Metamask import 1]]
Para importar tu clave, tendrás que ver el siguiente formulario:
[[https://github.com/lopezoscar/curso-blockchain/blob/master/wiki_images/metamask_import_2.png|alt=Metamask import 2]]

