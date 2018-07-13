WebSocket Session (WSS) is a lightweight [JSON-RPC 2.0](https://www.jsonrpc.org/specification) protocol that extends
a raw [WebSocket](https://www.w3.org/TR/websockets/) connection with
proxied peer to peer functionality. It may be used directly or as a reliable fallback / proxy or to establish other types of peer to peer connectivity (a signaling server for [WebRTC](https://webrtc.org/), for example).

 **This document describes the installation and operation of a basic, Node.js-based WebSocket Sessions server.**

### Step 1. Install and build the Node.js server ###

1. Download and install Node.js for your operating system: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)<br/>(you can [get creative](https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows#0) with this)
2. Download the WebSocket Sessions server for Node.js:
[https://github.com/monicanagent/cypherpoker.js](https://github.com/monicanagent/cypherpoker.js)
3. Download the WebSocket Sessions client for the browser:
[https://github.com/monicanagent/cypherpoker.js](https://github.com/monicanagent/cypherpoker.js)
4. Open a new terminal window / [Node.js command prompt](https://www.wikihow.com/Install-Node.Js-on-Windows).
5. In the terminal window / Node.js command prompt change to the **server root directory**:<br/>
`cd {wherever you placed / extracted the download from Step 1.2}/trunk/src/server/`<br/>
...or on Windows:<br/>
`cd {wherever you placed / extracted the download from Step 1.2}\trunk\src\server\`
6. Install the server's dependencies (build the server) by typing:<br/>
`npm install`
7. When step 6 is complete you can...

### Step 3: Start the server ###

In the **server root directory** (Step 1.5), run the server with default settings by typing:<br/>
`npm start`

### Step 4: Test the server ###

1. Change to the **client root directory**:<br/>
`cd {wherever you placed / extracted the download from Step 1.3}/trunk/src/web/`<br/>
...or on Windows:<br/>
`cd {wherever you placed / extracted the download from Step 1.3}\trunk\src\web\`
2. Open the files `Hello.html` in a browser (direct file link or through a web server).
3. The page should receive a response from the server's `api/Hello.js` script.

### Step 5: Stop the server ###

On most systems, typing CTRL-C in the open server window will stop the server. There are [other solutions](https://serverfault.com/questions/256331/how-to-stop-node-js-server) if that doesn't work.

### Optional: Build server code documentation ###

Change to the the **server root directory** (Step 1.5). A subfolder named `docs` will be generated here with the documentation by following these steps:

1. Install [JSDoc](https://www.npmjs.com/package/jsdoc) for Node.JS (you only need to do this once) by typing:<br/>
`npm i -g jsdoc`
2. Then type:<br/>
`npm run-script docs`
3. The `index.html` file in the generated `docs` folder is buried a few folders deep. It's this file that you can open in a browser to browse the in-depth code documentation.

If you experience problems, delete any `node_modules` folder and try these steps again. If you delete this folder you will need to run Step 1 again!
