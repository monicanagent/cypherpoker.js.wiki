The SRACrypto.js library performs the basic cryptographic operations of the SRA cryptosystem, such as those used by CypherPoker.JS

### Loading and starting SRACrypto ###

**IMPORTANT!**

Ensure that the [SRACrypto.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/SRACrypto.js) file and the [WorkerHost.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/WorkerHost.js) script (details [below](#required_files)), are loaded into the browser. Usually this is done in the `<head>` tag of your page HTML:
```
<html>
   <head>
      <script src="./scripts/libs/WorkerHost.js" type="text/javascript" language="javascript"></script>
      <script src="./scripts/libs/SRACrypto.js" type="text/javascript" language="javascript"></script>
      ...
```

...then create a `SRACrypto` instance:
```
//use 4 asynchronous workers for operations
var SRA = new SRACrypto(4);
```

### Using SRACrypto ###

All `SRACrypto` operations are carried out as asynchronous [Web Worker](https://en.wikipedia.org/wiki/Web_worker) operations and returned as Promises. If more operations are sent to `SRACrypto` than there are currently available workers, the operations are queued and invoked as soon as workers becomes available.

Because `SRACrypto` operations return Promises the results can be captured in `.then` statements:

```
SRA.invoke("randomPrime", {bitLength:1024, radix:16}).then(event => {
   console.log ("Generated prime value (hex): " + event.data.result);
});
```
... or in async functions:
```
async function cryptoTest() {

   //generate a prime
   var resultObj = await SRA.invoke("randomPrime", {bitLength:128, radix:16});
   var prime = resultObj.data.result;
   console.log ("New random prime: "+prime);

   //generate a keypair
   resultObj = await SRA.invoke("randomKeypair", {"prime":prime});
   var keypair1 = resultObj.data.result.keypair;
   console.log ("Keypair 1: "+JSON.stringify(keypair1));

   //generate another keypair
   resultObj = await SRA.invoke("randomKeypair", {"prime":prime});
   var keypair2 = resultObj.data.result.keypair;
   console.log ("Keypair 2: "+JSON.stringify(keypair2));

   //generate 1 plaintext "card" value (quadratic residue)
   resultObj = await SRA.invoke("randomQuadResidues", {"prime":prime, "numValues":1})
   var card = resultObj.data.result[0];
   console.log ("Plaintext card value (Quadratic Residue modulo prime): "+residue);

   //encrypt the generated "card" using the first keypair
   resultObj = await SRA.invoke("encrypt", {"value":card, "keypair":keypair1});
   var encrypted = resultObj.data.result;
   console.log ("Encrypted value: "+encrypted);

   //encrypt the encrypted value from above using the second keypair
   resultObj = await SRA.invoke("encrypt", {"value":encrypted, "keypair":keypair2});
   encrypted = resultObj.data.result;
   console.log ("Double-encrypted value: "+encrypted);

   //decrypt the double-encrypted value from above using the first keypair (note that this operation is commmutative)
   resultObj = await SRA.invoke("decrypt", {"value":encrypted, "keypair":keypair1});
   var decrypted = resultObj.data.result;
   console.log ("Single-decrypted value: "+decrypted);

   //decrypt the encrypted value from above using the second keypair
   resultObj = await SRA.invoke("decrypt", {"value":decrypted, "keypair":keypair2});
   decrypted = resultObj.data.result;

   //compare the decypted value to our generated "card" -- they should be the same
   console.log ("Plaintext value: "+decrypted);
   console.log ("Matches original card (Quadratic Residue)? "+(decrypted == card));
}

cryptoTest(); //run the test sequence
```

More examples, including handling of multiple ordered operations, can be found in the `SRACrypto` [code documentation](#build_documentation).

## <a name="required_files"></a>Required Files ##

The following file is required by [SRACrypto.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/SRACrypto.js) and should be loaded before the main script:

- [WorkerHost.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/WorkerHost.js): A (mostly) generic host script for asynchronous Web Workers.

The [SRACryptoWorker.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/SRACryptoWorker.js) file is loaded dynamically into the `WorkerHost` at runtime so ensure that it's present in the same directory as `WorkerHost.js`. **DO NOT** include it in a `<script>` tag in the page HTML!

### <a name="build_documentation"></a>Optional: Build the code documentation ###

The client code documentation can be accessed online at: [https://monicanagent.github.io/cypherpoker.js/web/0.3.1/SRACrypto.html](https://monicanagent.github.io/cypherpoker.js/web/0.3.1/SRACrypto.html)

...or you generate a generate it in a subfolder named `docs` in the repository's root folder by following these steps:

1. [Download and install NPM / Node.JS](https://www.npmjs.com/get-npm).
2. Download the `SRACrypto.js` file and associated scripts from:
[https://github.com/monicanagent/cypherpoker.js/trunk/src/web/](https://github.com/monicanagent/cypherpoker.js/trunk/src/web/)
3. Open a new terminal window / command prompt.
4. In the terminal window / command prompt change to the **client root directory**:<br/>
`cd {wherever you placed / extracted the download from Step 2}`
3. [Install JSDoc](https://www.npmjs.com/package/jsdoc) (you only need to do this once) by typing:<br/>
`npm i -g jsdoc`
4. Run the documentation script:<br/>
`npm run-script docs`
5. The `index.html` file in the generated `docs` folder is buried a few folders deep. It's this file that you can open in a browser to browse the in-depth code documentation, including `SRACrypto` and `WorkerHost`.
