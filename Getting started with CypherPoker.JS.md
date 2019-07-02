The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class is the gateway to CypherPoker.JS, providing lobby, table, and game management functionality in a single interface.

Each instance of the class is associated with one peer-to-peer networking connection in an isolated container, such as a WebSocket Session, which allows for multiple discrete connections in a single runtime (e.g. browser).

In other words, each [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class instance represents a unique player and lobby connection that can have multiple open tables and games within it.

## Creating an Instance ##

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) class requires a number of other classes and scripts to be present before it can be instantiated. These files can vary depending on the type of peer-to-peer networking being used and the game being managed. However, since it extends the [EventDispatcher](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/libs/EventDispatcher.js) class, this class **must** be present.

A typical `<head>` tag in your main HTML file looks something like this:

```
<head>
    <!-- Required by CypherPoker class and game -->

    <script src="./scripts/libs/EventDispatcher.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/EventPromise.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/RPC.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/TextEncoder.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/WSS.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/P2PRouter.js" type="text/javascript" language="javascript"></script>

    <!-- Required by game -->

    <script src="./scripts/libs/WorkerHost.js" type="text/javascript" language="javascript"></script>
    <script src="./scripts/libs/SRACrypto.js" type="text/javascript" language="javascript"></script>

    <!-- CypherPoker class -->

    <script src="./scripts/libs/CypherPoker.js" type="text/javascript" language="javascript"></script>
```   

The project's [index.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/index.js) file demonstrates how these files can be loaded dynamically at runtime instead of declaring them in the header.

Along with these scripts we also need to include a [settings](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#settings) object. This can be included in the page's scripts or markup, or can be loaded from an external `.json` file as demonstrated in the [index.js](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/index.js) file.


Because the [settings](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#settings) object is also shared with games it often contains additional information but at minimum it must specify the default peer-to-peer and cryptography interfaces:

```
{
   "p2p":{
      "create":"return (new P2PRouter())",
      "connectInfo":{
         "type":"wss",
         "url":"ws://localhost:8090"
      }
   },
   "crypto":{
      "create":"return (new SRACrypto(4))",
      "bitLength": 1024,
      "radix": 16
   }
}
```

Note that the `create` property is a JavaScript code snippet that's executed to create the instance for that category (`p2p` or `crypto`). Other properties are specific to the class being instantiated and will differ.

It's a good idea to check the most recent version of the [settings.json file](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/settings.json) in the repository to see what additional options are available.

Creating a new [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance is simply a matter of passing the [settings](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#settings) object to the constructor:

```
var settings={
   "p2p":{
      "create":"return (new P2PRouter())",
      "connectInfo":{
         "type":"wss",
         "url":"ws://localhost:8090"
      }
   },
   "crypto":{
      "create":"return (new SRACrypto(4))",
      "bitLength": 1024,
      "radix": 16
   }
}

var cypherpoker = new CypherPoker(settings);
```

If you need to further configure the new instance you can do so prior to calling its [start](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#start) function:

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

These events are detailed in the accompanying [code documentation](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html).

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

The [createTable](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#createTable) function accepts some additional parameters:

```
var tableInfo = {
   "description":"This is a new table I've created"
}
var tableID = String(Math.random()); //each player's table IDs must be unique!
var activateBeacon = false;

var tableObj = cypherpoker.createTable("New Table", 2, tableInfo, tableID, activateBeacon);
```

The function returns a [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#TableObject) instance that contains information about the newly created table.

Although we typically provide additional information for a table intended for a game (`tableInfo`), this is not a requirement.

Furthermore, if we choose not to activate the optional beacon to advertise the new table, as above, we can share our _hidden_ or _secret_ table with fellow peers through some other means (email, online discussion forum, etc.):
<a name="alt_join"></a>
```
console.log("Send this to other peers: ");
console.log(JSON.stringify(tableObj));
```

## Joining a Table ##

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance provides a convenient way to capture new table announcements; simply set the instance's [captureNewTables](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#captureNewTables) property to `true`:

```
cypherpoker.captureNewTables = true;
```

The [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance will dispatch a ["tablenew"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#event:tablenew) event every time it receives a new, unique table from a peer:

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
When capturing tables, the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance automatically adds them to its [announcedTables](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#announcedTables) array. We then pass one of these [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#TableObject) elements to the [joinTable](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#joinTable) function:

```
cypherpoker.joinTable(cypherpoker.announcedTables[0]);
```

This function returns a promise that will resolve when we've successfully joined the table (a ["tablejoin"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#event:tablejoin) event is dispatched when other peers join the table):

```
cypherpoker.joinTable(cypherpoker.announcedTables[0]).then(event => {
   console.log("We've joined the table:");
   console.log(cypherpoker.joinedTables[0].tableName);
});
```

We can also join a table by supplying the stringified [TableObject](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#TableObject) received through [some other means](#alt_join):
```
var tableObj={
   "tableID":"4508443642206996",
   "tableName":"New Table",
   "ownerPID":"89c7cebe734ca305339e02038696ec3fbae6bc014d626b67a213eb0007a9e0d2",
   "requiredPID":["*","*"],
   "joinedPID":["89c7cebe734ca305339e02038696ec3fbae6bc014d626b67a213eb0007a9e0d2"],
   "tableInfo":{}
}

cypherpoker.joinTable(tableObj).then(event => {
   console.log("We've joined the table:");
   console.log(cypherpoker.joinedTables[0].tableName);
});
```
Once we've joined a table it's added to the [CypherPoker](https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPoker.js) instance's [joinedTables](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#joinedTables) array with the most recently joined table at index 0.

<a name="table_ready"></a>When all of the required peers have joined the table, a ["tableready"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#event:tableready) event is dispatched:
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

Once we've joined the table we can send messages to its other peers using the [sendToTable](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#sendToTable) function:

```
cypherpoker.sendToTable(cypherpoker.joinedTables[0], "Hello!");
```

### Receiving ###

Receiving messages is achieved by listening to the ["tablemsg"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#event:tablemsg) event:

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
Keep in mind that all communication in CypherPoker.JS should be assumed to be public, even when using _semi-private_ channels such as tables.

 **Don't send sensitive or secret information over the peer-to-peer network!**

## Creating and Starting a Game ##

Before starting a game you will need a ["ready" table](#table_ready) -- that is, a table where all of the required players (peers), have joined.

Once we have a "ready" table we use the `cypherpoker` instance's [createGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#createGame) function:

```
//the following is just an example; additional information is usually required
var playerInfo = new Object();
playerInfo.firstName = "Joe";
playerInfo.lastName = "Poker";

var gameInstance = cypherpoker.createGame(cypherpoker.joinedTables[0], playerInfo);
gameInstance.start().onEventPromise("gameready").then(event => {
   console.log ("Game is ready.");
}).catch (err => {
   console.error(err.stack);
});
```

In this example we created a game on the first joined table (`joinTables[0]`), and supplied it with information about ourselves (`playerInfo`).

The [createGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#createGame) function returns a reference to a [CypherPokerGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html) instance which manages all of the information associated with the game.

To start the game, you need to call the instance's [start](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#start) function.

All players need to call [createGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#createGame) and [start](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#start) before the game can begin. When the game dispatches a ["gameready"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#event:gameready) event, all players have reported that they've successfully started their instance and the game is ready to be played.

Game instances are automatically pushed to the CypherPoker instance's [games](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPoker.html#games) array. The first game instance, for example, would be accessed using:

```
var firstGame = cypherpoker.games[0];
```


### Dealing Cards ###

The [CypherPokerGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html) instance tracks the state of the game internally so you won't have to manage information such as which player deals next.

Because the instance will throw an exception if you try to perform an action that is currently not allowed, it's recommended that most calls be enclosed in `try..catch` blocks or that `.then` and `.catch` handlers be included when using `async` functions outside of an asynchronous execution context.

For example, the [dealCards](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#dealCards) function is an `async` function:

```
cypherpoker.games[0].dealCards().then(selectedCards => {
   console.log("We've dealt new cards: " + selectedCards);
}).catch(err => {
   //can't deal cards right now
   console.error (err.stack);
})
```

You can also check the [canDeal](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#canDeal) property to see if it's safe to call [dealCards](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#dealCards):

```
if (cypherpoker.games[0].canDeal) {
   cypherpoker.games[0].dealCards();
}
```
An event listener is used to listen for the ["gamedeal"](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#event:gamedeal) event whenever new cards are dealt by other players:

```
cypherpoker.games[0].addEventListener("gamedeal", event => {
   console.log ("New cards have been dealt: "+event.cards);
})
```
In CypherPoker.JS, players take turns dealing cards, in order, with the dealer initiating the first deal (private / hole cards). In other words, [dealCards](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#dealCards) should first be called by the dealer, then by the player following the dealer, then by the next player, and so on.

## Betting ##

As with dealing, the [CypherPokerGame](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html) instance tracks the state of game betting internally.

Placing a bet is done via the asynchronous [placeBet](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#placeBet) function:

```
cypherpoker.games[0].placeBet(10).then(result => {
   //bet was successfully placed
}).catch(err => {
   //couldn't place bet
   console.error (err.stack);
})
```

The bet amount, or [placeBet](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#placeBet) parameter, can be either a `Number` or a `String` so that large values that are not natively supported by JavaScript (e.g. cryptocurrency amounts), can be used.

Because this value is converted to an arbitrary-length integer it must always represent the smallest denomination of the currency being used. For example, the bet amount would be in Satoshis if using Bitcoin, Wei if using Ether, pennies if using dollars, etc.

**Note: A bet amount of 0 or "0" represents a check or call action, and a bet amount of -1 or "-1" represents a fold action.**


The [canBet](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#canBet) property can be used to determine if we can place a bet at this time:

```
if (cypherpoker.games[0].canBet) {
   cypherpoker.games[0].placeBet(10);
}
```

The [bettingDone](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#bettingDone) property indicates whether the current round of betting is complete (i.e. new cards may be dealt or the game is done):

```
if (cypherpoker.games[0].bettingDone) {
   console.log("The current round of betting is done.");
}
```

The [gameDone](https://monicanagent.github.io/cypherpoker.js/web/0.5.1/CypherPokerGame.html#gameDone) property becomes true when the current game or hand is complete (all cards dealt and final round of betting complete, or all but one player have folded):

```
if (cypherpoker.games[0].gameDone) {
   console.log("The current game / hand is done.");
   //automatically restart the game
   cypherpoker.games[0].restartGame();
}
```
