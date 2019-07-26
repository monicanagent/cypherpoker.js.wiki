This document will guide you through the process of setting up the CypherPoker.JS Services Server to host private home games.

#### 1. Download and unzip the CypherPoker.JS Windows binary

- Go to the "Releases" page of the GitHub repository (https://github.com/monicanagent/cypherpoker.js/releases)
_-or-_ click on the "Releases" tab on the main project page (https://github.com/monicanagent/cypherpoker.js).

<img src="https://user-images.githubusercontent.com/9059336/61822079-c47c9500-ae26-11e9-88a5-1afc2b88a147.png">

- Scroll down to the latest / newest release and download the `.zip` file ...

<img src="https://user-images.githubusercontent.com/9059336/61822276-32c15780-ae27-11e9-8827-b97e98df48d6.png"><br/>


... to your desktop.


<img src="https://user-images.githubusercontent.com/9059336/61822347-54bada00-ae27-11e9-8db8-a68431a99099.png">

- Find the downloaded file on your desktop and unzip it.

<img src="https://user-images.githubusercontent.com/9059336/61823234-60a79b80-ae29-11e9-9e9e-4d8cba0834aa.png">

#### 2. Make sure that blockchain functionality is enabled

- Find the `server` folder inside the unzipped files. The full path is: `...\Desktop\CypherPokerJS_win64_0.5.1\CypherPokerJS\resources\app\server`

<img src="https://user-images.githubusercontent.com/9059336/61823452-de6ba700-ae29-11e9-937b-2bf0f1ca92ec.png">

- Using your favourite text editor (e.g. Notepad, [Atom](https://atom.io/), etc.), open the `config.json` file in the `server` folder.

<img src="https://user-images.githubusercontent.com/9059336/61823733-589c2b80-ae2a-11e9-80d6-213a0da492cf.png">

- Scroll down to the `handlers` section and make sure that the "Blockstream API Bitcoin Handler" and "Bitcoin.com API Bitcoin Cash Handler" are enabled (`"enabled": true`).
  - The "CryptoAPIs Bitcoin Cash Handler". "BlockCypher API Cryptocurrency Handler", "Native Bitcoin Core (bitcoind) Handler", and "Native Bitcoin Cash (bitcoind) Handler" handlers should be disabled (`"enabled": false`).

<img src="https://user-images.githubusercontent.com/9059336/61824452-065c0a00-ae2c-11e9-8ce1-0c6bb2e64544.png">

#### 3. Configure the HD wallets

- Now scroll down to the `wallets` section. Note the `bitcoin`, `test3`, `bitcoincash`, and `bchtest` sections; these contain HD wallet information for Bitcoin, Bitcoin testnet (test3), Bitcoin Cash, and Bitcoin Cash testnet respectively. We will update these in the next step.

<img src="https://user-images.githubusercontent.com/9059336/61826083-b121f780-ae2f-11e9-828b-d0902b6b61bd.png">

- Visit the HD Wallet Generator utility page to generate new wallets for Bitcoin and Bitcoin Cash, both mainnet and testnet: https://monicanagent.github.io/cypherpoker.js/utils/HDWalletGenerator/

<img src="https://user-images.githubusercontent.com/9059336/61824906-2e983880-ae2d-11e9-8ba8-14d0c70bec96.png">

- For extra security it's recommended that you disconnect from any network you're connected to and generate new wallets by clicking the `GENERATE NEW WALLETS` button at the bottom of the page. **MAKE SURE TO SAVE THIS INFORMATION TO A SECURE LOCATION!** With these keys CypherPoker.JS can re-create all deposit addresses and associated accounts; without it, any deposits may be lost (inaccessible) _forever_. Seriously ... back it up now!

<img src="https://user-images.githubusercontent.com/9059336/61825126-acf4da80-ae2d-11e9-9090-cab20da76272.png">

- Now replace each `"xprv"` and `"tprv"` values in the `config.json` file's `wallets` section with ones generated using the HD Wallet generator.
  - Make sure that you're updating both the correct cryptocurrency as well as its associated network (mainnet or testnet). Recall that `"bitcoin"` is the **Bitcoin mainnet**, `"test3"` is the **Bitcoin testnet**, `"bitcoincash"` is the **Bitcoin Cash mainnet**, and `"bchtest"` is the **Bitcoin Cash testnet**.
  - Also make sure that the `"xprv..."` and `"tprv..."` values are surrounded by quotes.

<img src="https://user-images.githubusercontent.com/9059336/61834028-56df6180-ae44-11e9-8cb4-7bb0525d2aa9.png">

#### 4. Configure the Services fees

- Scroll farther down the `config.json` file to the `bitcoin` and `bitcoincash` sections. Each contains a sub-section named `defaults` where you'll find a `main` (mainnet) and `test3` or `test` section (testnet). Here you can specify both the `minerFee` and the `depositfee` for each cryptocurrency and their sub-types (networks).
   - Note that each fee is **in satoshis** and must be enclosed in quotes.
<br/>
<br/>
	<img src="https://user-images.githubusercontent.com/9059336/61882559-be3df580-aec6-11e9-8988-05c168edd710.png">
<br/>
	<img src="https://user-images.githubusercontent.com/9059336/61882592-cf870200-aec6-11e9-903f-407d5546528e.png">

- Save and close the `config.json` file.

#### 5. Start the Services server

- Go back up a few folders to the main `CypherPokerJS` folder. Find the `cypherpokerjs.exe` file and run it.

<img src="https://user-images.githubusercontent.com/9059336/61888217-2396e400-aed1-11e9-8c1b-053ae0e83d8d.png">

- In CypherPoker.JS' main menu, select `CONNECTIVITY`.

<img src="https://user-images.githubusercontent.com/9059336/61888766-1b8b7400-aed2-11e9-9a6d-1fdb52f7349d.png">

- In the pulldown labeled "_Enable external access to API / P2P services using_", select the type of tunnel connection to open for players to connect to. Use "**WSSTunnel**" for universal connectivity (web and desktop), or select "**SSHTunnel**" if all players are using the desktop version.

<img src="https://user-images.githubusercontent.com/9059336/61900746-3f5bb380-aeec-11e9-9074-5ee7f5ea7829.png">

- Click the toggle button next to the pulldown to enable external access. The SDB connection string will appear in the text box below. Click on the `COPY TO CLIPBOARD` button to copy the SDB to your system clipboard.

<img src="https://user-images.githubusercontent.com/9059336/61901061-edfff400-aeec-11e9-950d-eb3387f91e75.png">

- Send the SDB (via email, IM, etc.), to players who want to connect to and use your services. To connect, they will need to open the `CONNECTIVITY` panel from the `MAIN MENU`, paste the provided SDB into the "_Connect using Services Descriptor Bundle (SDB)_" field, and click `CONNECT`.
  - Note that the web version of CypherPoker.JS doesn't include the Services control portion of the `CONNECTIVITY` interface, only the desktop version does.

<img src="https://user-images.githubusercontent.com/9059336/61901247-518a2180-aeed-11e9-87cf-c01cc61d5f14.png">

- Your CypherPoker.JS Services Server can now be used to create and manage accounts, play and settle games, etc. Although you don't have to play, remember to keep the application running while there are players connected!
