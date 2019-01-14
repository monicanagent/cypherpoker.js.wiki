WebSocket Sessions (WSS) is a lightweight [JSON-RPC 2.0](https://www.jsonrpc.org/specification) protocol that extends a raw [WebSocket](https://www.w3.org/TR/websockets/) connection with
proxied peer to peer functionality. It may be used directly, as a reliable fallback, or to establish other types of peer to peer connectivity (a signaling server for [WebRTC](https://webrtc.org/), for example).

**This document describes how to establish and use an open session to communicate with peers through modern browser-based clients.**

### Establishing a Session ###

**IMPORTANT!**

Ensure that the WebSocket Sessions and its associated scripts (details [below](#required_files)), are loaded into the browser. Usually this is done in the `<head>` tag of your page HTML:
```
<html>
   <head>
      <script src="./scripts/libs/EventDispatcher.js" type="text/javascript" language="javascript"></script>
      <script src="./scripts/libs/EventPromise.js" type="text/javascript" language="javascript"></script>
      <script src="./scripts/libs/RPC.js" type="text/javascript" language="javascript"></script>
      <script src="./scripts/libs/TextEncoder.js" type="text/javascript" language="javascript"></script>
      <script src="./scripts/libs/WSS.js" type="text/javascript" language="javascript"></script>
      ...
```

...then create and connect a WebSocket Session:

```
var wssServerURL = "ws://localhost:8090";
var session = null; //will be assigned on a successful connection
var sessionReady = false; //don't try to send or receive until this is true

if ((WSS == undefined) || (WSS == null)) {
   console.log("WSS.js script not loaded!")
} else {

   async function startWebSocketSession(wssURL) {
      var sessionInstance = new WSS (wssURL);
      var websocket = await session.connect(wssURL);
      return (sessionInstance);
   }

   startWebSocketSession(wssServerURL).then(sessionInstance => {
      session = sessionInstance;
      sessionReady = true;
      alert ("WebSocket Session established!");
      //"session" is ready!
   }).catch(err => {
      alert ("Error starting WebSocket Session:\n" + err);
   });
}
```

## <a name="sending_messages"></a>Sending Messages ##

Once a Session is established (the `session` variable is set and <code>sessionReady===true</code>), messages can be sent to connected peers through the `WSS` instance.

There are two main peer message types:

- **broadcast**: Sent to any peers connected to the WSS server.
- **direct**: Sent to a specific list of peers.

### Broadcast Messages ###

Broadcasting is done via the `broadcast` function of the `WSS` instance:

```
session.broadcast("Hello everyone!")
```
_Example (received by all connected peers):_<br/>
`{"jsonrpc":"2.0","result":{"type":"broadcast","from":"72f09a83f1569cf62a96672d05d804e4262c7db1c0a19c0ddce333b60ec05d62","data":"Hello everyone!"}}`

### Direct Messages ###

Direct messages are sent using the `send` function and require the private IDs of recipients in an array. A direct message can be sent to one peer:
```
session.send("Just between you and me...", ["fd94de39ce055ab121022e0a5bf8361e821270044ccaf678d4512bb3a16ec674"]);
```

_Example (received by 1 peer):_<br/>
`{"jsonrpc":"2.0","result":{"type":"direct","from":"99fc58f2d7de362b89edcc3ca55006d159fd06715e56b939c18eb7087de65368","data":"Just between you and me..."}}`

...or multiple peers:
```
session.send("Hello to you both!", ["fd94de39ce055ab121022e0a5bf8361e821270044ccaf678d4512bb3a16ec674", "b121022e0a5bf8361e821270044ccaf678d4fd94de39ce055a5a16ec67412bb3"]);
```

_Example (received by 2 peers):_<br/>
`{"jsonrpc":"2.0","result":{"type":"direct","from":"99fc58f2d7de362b89edcc3ca55006d159fd06715e56b939c18eb7087de65368","data":"Hello to you both!"}}`

## Receiving Messages ##

Messages may be received at any time so only asynchronous methods may be used to capture them.

### Peer Messages ###

To listen for peer messages you can use standard events:

```
session.addEventListener("message", function(message) {
   console.log ("Received message: "+JSON.stringify(message));
   //do something with the message here
})
```
```
function messageListener(message) {
   console.log ("Received message: "+JSON.stringify(message));
   //do something with the message here
}
session.addEventListener("message", messageListener);
```
... or async functions:

```
async function messageProcessor() {
   while (true) {
      let message = await session.onEventPromise("message");
      console.log ("Received message: "+JSON.stringify(message));
      //do something with the message here
   }
}
messageProcessor(); //start processing incoming messages
```

Some example peer messages are shown in the _[Sending Messages](#sending_messages)_ section.

By stringifying the `message` object you can examine the structure of the received message and decide how you want to process it. Recall that there are only <code>broadcast</code> and <code>direct</code> peer message types exchanged in WebSocket Sessions.

### Server Update Messages ###

Server update messages are nearly identical to peer messages except that they are generated by the server (they can't be sent by peers), their message type is "update", and the dispatched event is also of type <code>update</code>:

```
session.addEventListener("update", function(message) {
   console.log ("Received server update: "+JSON.stringify(message));
   //do something with the update message here
})
```

An update message including a <code>from</code> property indicates that the message was initiated by that peer, usually via some API call:

```
{"jsonrpc":"2.0","result":{"type":"update","from":"99fc58f2d7de362b89edcc3ca55006d159fd06715e56b939c18eb7087de65368","data":"Just between you and me..."}}
```

...otherwise this property is omitted:

```
{"jsonrpc":"2.0","result":{"type":"update","time":"15:35"}}
```


### Session Messages ###

In addition to peer and server update messages, a "session"  [notification](https://www.jsonrpc.org/specification#notification) message is [handled](https://github.com/monicanagent/cypherpoker.js/blob/114b9ccf7aef110b1e1f9f57451e2ff5406496df/src/web/scripts/libs/WSS.js#L296-L319) by the `WSS` instance which dispatches events such as `peerconnect` and `peerdisconnect`:
```
session.addEventListener("peerconnect", onPeerConnect);
session.addEventListener("peerdisconnect", onPeerDisconnect);

function onPeerConnect(event) {
   console.log ("A new peer has connected: "+event.data.result.connect);
   console.log ("All currently connected peers: "+session.peers);
}

function onPeerDisconnect(event) {
   console.log ("A peer has disconnected: "+event.data.result.disconnect);
   console.log ("All currently connected peers: "+session.peers);
}
```
_Example (connect):_<br/>
`{"jsonrpc":"2.0","result":{"type":"session","connect":"99fc58f2d7de362b89edcc3ca55006d159fd06715e56b939c18eb7087de65368"}}`

_Example (disconnect):_<br/>
`{"jsonrpc":"2.0","result":{"type":"session","disconnect":"99fc58f2d7de362b89edcc3ca55006d159fd06715e56b939c18eb7087de65368"}}`

## <a name="required_files"></a>Required Files ##

These files are required by [WSS.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/WSS.js) and should be loaded before the main script:

- [EventDispatcher.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventDispatcher.js): Adds event dispatching / emitting functionality to non-DOM objects such as WSS instances. The WSS class extends EventDispatcher.
- [EventPromise.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventPromise.js): Adds global support for binding events to Promises (`onEventPromise` function).
- [RPC.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/RPC.js): Creates and sends [JSON-RPC 2.0](https://www.jsonrpc.org/specification) requests via XMLHTTPRequest or WebSocket transports and returns reply Promises.
- [TextEncoder.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/TextEncoder.js): Polyfill for the [TextEncoder](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder) API. Used by WSS' [SHA256 hash function](https://github.com/monicanagent/cypherpoker.js/blob/114b9ccf7aef110b1e1f9f57451e2ff5406496df/src/web/scripts/libs/WSS.js#L41-L48) to confirm or generate private IDs as returned by the [WSS server](https://github.com/monicanagent/cypherpoker.js/wiki/WebSocket-Sessions-(server-Node.js)).

### Optional: Build client code documentation ###

The client code documentation can be accessed online at: [https://monicanagent.github.io/cypherpoker.js/web/0.3.1/index.html](https://monicanagent.github.io/cypherpoker.js/web/0.3.1/index.html)

...or you can generate it in a subfolder named `docs` in the repository's `web` folder by following these steps:

1. [Download and install NPM / Node.JS](https://www.npmjs.com/get-npm).
2. Download the WebSocket Sessions client and server:
[https://github.com/monicanagent/cypherpoker.js/](https://github.com/monicanagent/cypherpoker.js/)
3. Open a new terminal window / command prompt.
4. In the terminal window / command prompt change to the **client root directory**:<br/>
`cd {wherever you placed / extracted the download from Step 2}/trunk/src/web/`<br/>
...or on Windows:<br/>
`cd {wherever you placed / extracted the download from Step 2}\trunk\src\web\`
3. [Install JSDoc](https://www.npmjs.com/package/jsdoc) (you only need to do this once) by typing:<br/>
`npm i -g jsdoc`
4. Run the documentation script:<br/>
`npm run-script docs`
5. The `index.html` file in the generated `docs` folder is buried a few folders deep. It's this file that you can open in a browser to browse the in-depth code documentation.
