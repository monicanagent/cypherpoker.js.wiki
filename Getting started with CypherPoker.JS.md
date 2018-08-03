# Getting started with CypherPoker.JS #

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class is the gateway to CypherPoker.JS, providing lobby, table, and game management functionality in a single interface.

Each instance of the class is associated with one peer-to-peer networking connection in an isolated container, such as a WebSocket Session, which allows for multiple discrete connections in a single runtime (e.g. browser).

Another way to look at this is that each [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class represents a unique player and lobby connection that can have multiple open tables and games within it.

## Creating an Instance ##

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class requires a number of other classes and scripts to be present before it can be instantiated. These files can vary depending on the type of peer-to-peer networking being used and the game being managed. However, since it extends the `EventDispatcher` class, this class **must** be present.

A typical `<head>` tag in your main HTML file looks something like this:

```
<head>
    <!-- Required by CypherPoker class and game -->

    <script src="./scripts/libs/EventDispatcher.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/EventPromise.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/RPC.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/TextEncoder.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/WSS.js" type="text/javascript" language="javascript"></script>

    <!-- Required by game -->

    <script src="./scripts/libs/WorkerHost.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/SRACrypto.js" type="text/javascript" language="javascript"></script>

    <!-- CypherPoker class -->

    <script src="./scripts/libs/CypherPoker.js" type="text/javascript" language="javascript"></script>
```   

The project's [index.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/index.js) file demonstrates how these files can be loaded dynamically at runtime instead of declaring them in the header.

Along with these scripts we also need to include a `settings` object. This can be included in the page's scripts or markup, or can be loaded from an external `.json` file as demonstrated in the [index.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/index.js) file.

Because the `settings` object is also shared with games it often contains additional information but at minimum it must specify the default peer-to-peer and cryptography interfaces:

```
{
   "p2p":{
      "create":"return (new WSS())",
      "connectURL":"ws://localhost:8090"
   },
   "crypto":{
      "create":"return (new SRACrypto(4))",
      "bitLength": 1024,
      "radix": 16
   }
}
```

Note that the `create` property is a JavaScript code snippet that's executed to create the instance for that category (`p2p` or `crypto`). Other properties are specific to the class being instantiated and will differ.

Creating a new [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance is simply a matter of passing the `settings` object to the constructor:

```
var settings={
   "p2p":{
      "create":"return (new WSS())",
      "connectURL":"ws://localhost:8090"
   },
   "crypto":{
      "create":"return (new SRACrypto(4))",
      "bitLength": 1024,
      "radix": 16
   }
}

var cypherpoker = new CypherPoker(settings);
```

If you need to further configure the new instance you can do so prior to calling its `start` function:

```
cypherpoker.start().then(result => {
   console.log ("CypherPoker.JS instance fully started and connected.");
}).catch(err => {
   console.error ("CypherPoker.JS instance couldn't connect to peer-to-peer network:\n"+err.stack);
});
```

Like most of CypherPoker.JS, you can also use event listeners (or hybrid [event-promises](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventPromise.js)), with the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance:

```
function onCypherPokerStart(event) {
   console.log ("CypherPoker.JS instance fully started and connected.");
}

cypherpoker.addEventListener("start", onCypherPokerStart);
cypherpoker.start();
```

These events are detailed in the accompanying [code documentation](https://monicanagent.github.io/cypherpoker.js/web/0.0.1/CypherPoker.html).

## Creating a Table ##

A [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) table is simply an invitational group of peers that's owned and managed by another peer such as us.

Another way to look at a table is as a traditional online chat room in which one of the participants is also the owner/manager of the room.

Creating a table through the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance requires just two parameters, a _table name_ and required _number_ of peers (other than ourselves):

```
cypherpoker.createTable("New Table", 2);
```

This will create a table for 3 peers (ourselves and 2 others), named "New Table", and automatically begin advertising it over the peer-to-peer network for peers to join. As the table's owner we automatically join it.

The second parameter can also be used to identify specific peers that are allowed to join, as an array:

```
var requiredPeers = ["03ccc358a8e2a83872f1d055b569a3454a8b611498344123d8dd9c5f1c5fa5a5", "39e474ebc8918aea8e2aea70c1ffcfd3724353d7b29f593130464cad5557e286"];
cypherpoker.createTable("New Table", requiredPeers);
```

A special private peer ID ("*") can be used to specify _any_ peer:

```
var requiredPeers = ["*", "39e474ebc8918aea8e2aea70c1ffcfd3724353d7b29f593130464cad5557e286"];
cypherpoker.createTable("New Table", requiredPeers);
```

Using only this "wildcard" ID in an array...

```
var requiredPeers = ["*", "*"];
cypherpoker.createTable("New Table", requiredPeers);
```

...is equivalent to specifying the _number_ of peers:

```
cypherpoker.createTable("New Table", 2);
```

The `createTable` function accepts some additional parameters:

```
var tableInfo = {
   "description":"This is a new table I've created"
}
var tableID = String(Math.random()); //each player's table IDs must be unique!
var activateBeacon = false;

var tableObj = cypherpoker.createTable("New Table", 2, tableInfo, tableID, activateBeacon);
```

The function returns a [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.0.1/global.html#TableObject) instance that contains information about the newly created table.

Although we typically provide additional information for a table intended for a game (`tableInfo`), this is not a requirement.

Furthermore, if we choose not to activate the optional beacon to advertise the new table, as above, we can share our _hidden_ or _secret_ table with fellow peers through some other means (email, online discussion forum, etc.):
<a name="alt_join"></a>
```
console.log("Send this to other peers: ");
console.log(JSON.stringify(tableObj));
```

## Joining a Table ##

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance provides a convenient way to capture new table announcements; simply set the instance's `captureNewTables` property to `true`:

```
cypherpoker.captureNewTables = true;
```

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance will dispatch a "tablenew" event every time it receives a new, unique table from a peer:

```
function onAnnounceNewTable(event) {
   var tableObj = event.data.result.data;
   console.log("A new table has been announced:");
   console.log(JSON.stringify(tableObj));
}

cypherpoker.addEventListener("tablenew", onAnnounceNewTable);
```

The same functionality can be achieved with an [event-promise](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventPromise.js) in an `async` function...

```
async function onAnnounceNewTable() {
   while (true) {
      let event = await cypherpoker.onEventPromise("tablenew");
      let tableObj = event.data.result.data;
      console.log("A new table has been announced:");
      console.log(JSON.stringify(tableObj));
   }
}

onAnnounceNewTable();
```
...or using a `then` handler:

```
cypherpoker.onEventPromise("tablenew").then(event => {
   let tableObj = event.data.result.data;
   console.log("A new table has been announced:");
   console.log(JSON.stringify(tableObj));
});
```
When capturing tables, the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance automatically adds them to its `announcedTables` array. We then pass one of these [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.0.1/global.html#TableObject) elements to the `joinTable` function:

```
cypherpoker.joinTable(cypherpoker.announcedTables[0]);
```

This function returns a promise that will resolve when we've successfully joined the table (a "tablejoin" event is dispatched when other peers join the table):

```
cypherpoker.joinTable(cypherpoker.announcedTables[0]).then(event => {
   console.log("We've joined the table:");
   console.log(cypherpoker.joinedTables[0].tableName);
});
```

We can also join a table by supplying the stringified [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.0.1/global.html#TableObject) received through [some other means](#alt_join):
```
var tableObj={
   "tableID":"4508443642206996",
   "tableName":"New Table",
   "ownerPID":"89c7cebe734ca305339e02038696ec3fbae6bc014d626b67a213eb0007a9e0d2",
   "requiredPID":["*","*"],
   "joinedPID":["89c7cebe734ca305339e02038696ec3fbae6bc014d626b67a213eb0007a9e0d2"],
   "tableInfo":{}
}

cypherpoker.joinTable(cypherpoker.announcedTables[0]).then(event => {
   console.log("We've joined the table:");
   console.log(cypherpoker.joinedTables[0].tableName);
});
```
Once we've joined a table it's added to the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance's `joinedTables` array with the most recently joined table at index 0.

When all of the required peers have joined the table, a "tableready" event is dispatched:
```
function onTableReady(event) {
   console.log("The table is ready:");
   console.log(event.table.tableName);
}

cypherpoker.addEventListener("tableready", onTableReady);
```
We may communicate with a table even if all required peers have not yet joined; a "ready" table simply indicates that the peers _required for a game_ (or some other activity), have joined.

## Communicating with a Table ##

### Sending ###

Once we've joined the table we can send messages to its other peers using the `sendToTable` function:

```
cypherpoker.sendToTable(cypherpoker.joinedTables[0], "Hello!");
```

### Receiving ###

Receiving messages is achieved by listening to the "tablemsg" event:

```
function onTableMessage(event) {
   console.log ("Received message from: "+event.result.from);
   console.log ("For table: "+event.result.data.tableName);
   console.log ("Message: "+event.result.data.message);
}
```

This can also be accomplished using an [event-promise](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventPromise.js):

```
async function captureMessages() {
   while (true) {
      let event = await cypherpoker.onEventPromise("tablemsg");
      console.log ("Received message from: "+event.result.from);
      console.log ("For table: "+event.result.data.tableName);
      console.log ("Message: "+event.result.data.message);
   }
}
```
---
Keep in mind that all communication in CypherPoker.JS should be assumed to be public, even when using _semi-private_ channels such as tables. **Don't send sensitive or secret information over the peer-to-peer network!**
