WebSocket Sessions (WSS) is a lightweight [JSON-RPC 2.0](https://www.jsonrpc.org/specification) protocol that extends a raw [WebSocket](https://www.w3.org/TR/websockets/) connection with
proxied peer to peer functionality. It may be used directly or as a reliable fallback / proxy or to establish other types of peer to peer connectivity (a signaling server for [WebRTC](https://webrtc.org/), for example).

**This document describes how to establish and use an open session to communicate with peers through modern browser-based clients.**

### Establishing a Session ###

Ensure that [WSS.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/WSS.js) and required scripts are loaded into the browser. Then:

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
      //"session" is now good to go!
   }).catch(err => {
      alert ("Error starting WebSocket Session:\n" + err);
   });
}
```

## Sending Messages ##

Once a Session is established (<code>sessionReady==true</code>), messages are sent via the `WSS_Send` RPC call. There are two main types of send:

- **broadcast**: Sent to any peers connected to the WSS server.
- **direct**: Sent to a specific list of peers.

Continuing the example above (the `session` variable should be set and <code>sessionReady==true</code>):

```
session.broadcast("Hello everyone!")
```
Direct messages are sent using the `send` function and includes the private ID(s) of recipient(s) in an array:
```
session.send("Hello to you both!", ["fd94de39ce055ab121022e0a5bf8361e821270044ccaf678d4512bb3a16ec674", "b121022e0a5bf8361e821270044ccaf678d4fd94de39ce055a5a16ec67412bb3"]);
```
```
session.send("Just between you and me...", ["fd94de39ce055ab121022e0a5bf8361e821270044ccaf678d4512bb3a16ec674"]);
```
## Receiving Messages ##

Messages may be sent from other peers at any time so only asynchronous methods may be used for incoming messages from a WSS instance.

You can use standard events:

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
... or as async functions:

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

The JSON stringification should reveal the structure of the received messages and you can then decide how you want to process them. Recall that there are only <code>broadcast</code> and <code>direct</code> types of messages exchanged in WebSocket Sessions at the moment.
