# Curso Blockchain

## Pre requisitos
Tener instalado Node.js >= 9

## Instalar Go-Ethereum: 
### Windows https://geth.ethereum.org/downloads/

### Linux
```bash
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get install ethereum
```

### Mac
```bash
brew tap ethereum/ethereum
brew install ethereum
```
Ver https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Mac

### Para testear
```bash
geth --version
```

## Configuración

### Crea una carpeta con el nombre que quieras
```bash 
mkdir eth
```

### Creación del archivo genesis.json

El archivo genesis.json sirve para indicar cuál nuestro bloque génesis o bloque inicial. Para crearlo hay que realizar los siguientes pasos en la terminal.

```bash
cd eth

puppeth
```
Ingresarás en un modo de consola de puppeth, en el cual deberás elegir las siguientes opciones.

```bash
name: el que vos quieras.
2. Configure new genesis
1. Ethash - Proof of Work
0x (no colocar nada aquí)
0  (network)
2. Manage existing genesis
2. Export genesis configuration
```

En exportar, nombrar al archivo genesis.json. Si te equivocaste, podes renombrar el archivo con 
```bash
mv archivo.json genesis.json
```
Para ver que signfica cada parámetro, haz click [aquí](https://respuestas.me/q/Qu-significa-cada-par-metro-de-genesis-json-25227170970)

#### Edición del archivo genesis.json para generar el concenso
Es necesario definir con la comunidad un bloque inicial. Para ello, se debe generar un hash a partir de un texto en común. 
Como prueba elegimos el texto **concenso**, luego generamos un hash SHA-256 con ese texto.
```461675EECB0FA18FD92742747B73A67161534BD888E6C00D225436F2BBBAA8C1```

Editamos el archivo genesis.json, en el campo extraData 0x{hash}.
y agregamos:
```json
{
  "extraData": "0x461675EECB0FA18FD92742747B73A67161534BD888E6C00D225436F2BBBAA8C1"
}
```

También es necesario cambiar el chainId por un número mayor a 0, como por ejemplo, el número 22
```json
"config": {
    "chainId": 22
}
```

### Creación del node1
Siempre dentro de la carpeta **eth**.

Vamos a crear un full node, que es aquél que posee toda la blockchain para verificar.
Abrimos una terminal y la dividimos en dos pantallas.

**En la terminal 1**
```bash
mkdir node1
geth --datadir="./node1"  init "genesis.json"
geth --datadir="./node1"  account new
geth --rpc --rpcport 8545 --networkid 0 --datadir="./node1" --rpccorsdomain "*" --rpcaddr "0.0.0.0"
```

**En la terminal 2**
```bash
geth attach ipc:./node1/geth.ipc
```
Luego de ejecutar este comando, se ingresa a una consola. En esta consola se pueden ejecutar comando de web3, que es una libreria javascript para interactuar con la blockchain.

```bash
web3.eth.accounts
```
Muestra el array de cuentas
```bash
web3.eth.accounts[0]
```
Es la dirección de la cuenta del minero
```bash
web3.getBalance(web3.eth.accounts[0])
```
Es el dinero de la cuenta del minero

### Empezar a minar
```bash
miner.start(1); admin.sleepBlocks(10); miner.stop() # usa un procesador minar.start(1)
```
Cuando el comando termine, la consola dirá **true**. Mientras podés revisar la terminal 1 donde se están ejecutando las verificaciones y las confirmaciones de los bloques.

El minero (tu computadora) minará y luego como sos el único nodo que puede minar, seguro que encontrarás el hash con todos los ceros y cobrarás el premio.

Para revisar tu balance, ejecuta:
```
web3.getBalance(web3.eth.accounts[0])
```

### Crear otra cuenta
En la terminal, ejecutar el comando de web3, el cual pedirá un passphrase, este importante ya que lo utilizarás luego para realizar una transferencia.

```bash
web3.personal.newAccount()
```

### Enviar una transferencia

Enviaremos 0.05 ether de la cuenta 0 del minero a la nueva cuenta. El gas es la comisión que recibe el minero por procesar la transacción.
```bash
web3.eth.sendTransaction({from:web3.eth.accounts[0], to:web3.eth.accounts[1], value: web3.toWei(0.05, "ether"), gas:21000});
```

Si falla indicando que la cuenta está bloqueada, hay que desbloquearla.
```bash
web3.personal.unlockAccount(web3.eth.accounts[0], "<PASSPHRASE>", 10000); 
```

Una vez que se envió la transacción, esta no estará procesada hasta que el minero no mine. 
Para ver las transacciones pendientes:
```bash
eth.pendingTransactions
```
```javascript
[{
    blockHash: null,
    blockNumber: null,
    from: "0x70812ee9a9c7bee2ca469572f0f0dc924f7b0f7b",
    gas: 21000,
    gasPrice: 18000000000,
    hash: "0x54f51458b70421f1939f4640ed3f2335a1703dc6881ba9adfec4debcc0b2a498",
    input: "0x",
    nonce: 0,
    r: "0x5879a47b31c0042f6211671005d81c31c47ee5c136d19ec03984fbb916aadc83",
    s: "0xfdbe95f2dba5e8f38136f7df14e324c6bcc744dc36167c1830ef85bc8ee4c86",
    to: "0xf2896b193f6f9548d1259d25d825bd4808be125f",
    transactionIndex: 0,
    v: "0x50",
    value: 50000000000000000
}]
```
Entonces ejecutar el siguiente comando para minar:
```bash
miner.start(1); admin.sleepBlocks(10); miner.stop()
```
Luego de que retorne true, si ejecutamos ```bash eth.pendingTransactions ``` vamos a poder ver un array vacío.