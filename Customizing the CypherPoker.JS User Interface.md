The instructions in this wiki are intended to be used with the [files in the web folder](https://github.com/monicanagent/cypherpoker.js/tree/master/src/web) which are rendered by standard browsers in the _web_ version of CypherPoker.JS, and by Chrome in the desktop (Electron) version.

Unless otherwise stated, all page markup is [HTML5](https://www.w3.org/TR/html52/) and associated stylesheets are [CSS3](https://www.w3.org/Style/CSS/specs.en.html).

## Quick Start

Most of CypherPoker.JS' user interface is dynamically generated using HTML snippets called templates stored in the in the [.../web/templates](https://github.com/monicanagent/cypherpoker.js/tree/master/src/web/templates) folder.

In the Windows version of CypherPoker.JS this folder is located in the `{root}/resources/app/web/templates` folder where `{root}` is the installation path of the application.

Most template files can be altered freely and the results can be viewed by restarting / reloading the application. The only major caveat is that each template file must have _only one_ main `<div>` element that contains its content (the content may contain any number of child `<div>` elements, however).

Have a look at the <a href="#metatags"><code>metatags</code></a> section below for information on which `%...%` tags are available for their respective templates.

### <a id="index.html" name="index.html">.../web/index.html</a>

The <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/index.html"><code>.../web/index.html</code></a> file is the default client file loaded by both the web and desktop versions of CypherPoker.JS

This file defines a number of empty `<div>` elements to contain various dynamic user interface components, and is responsible for loading the startup <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/index.js"><code>.../web/scripts/index.js</code></a> file and the global <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/styles/index.css"><code>.../web/styles/index.css</code></a> stylesheet file.

The `.../web/scripts/index.js` script is responsible for loading up the additional scripts in the `.../web/scripts` and `.../web/scripts/libs` directories. One of these is the <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/scripts/CypherPokerUI.js"><code>.../web/scripts/CypherPokerUI.js</code></a> which is responsible for loading the templates defined in the <a href="#index.json"><code>.../web/templates/index.json</code></a> file via the <a href="https://monicanagent.github.io/cypherpoker.js/web/0.5.0/CypherPokerUI.html#loadTemplates"><code>CypherPokerUI.loadTemplates</code></a> function.

### <a id="index.json" name="index.json">.../web/templates/index.json</a>

The <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/index.json"><code>.../web/templates/index.json</code></a> file is, as the name implies, a [JSON-formatted](https://www.json.org/) data file containing a single top-level indexed array of objects. Each array element represents a single template file, each of which contains one or more sub-templates.

A sample element in this array looks like this:

```
{
   "url":"./templates/mainMenu.html",
   "name":"mainMenu",
   "target":"#mainMenu",
   "append":true,
   "hidden":false
}
```

All object properties are required. These include:

###### <a id="index.json_url" name="index.json_url">url</a>

The `url` property defines the URL from which this template is loaded. Note that the path shown is relative to the `web` folder. An absolute path or external URL is also valid here.

###### <a id="index.json_name" name="index.json_name">name</a>

The `name` property is used as a parameter for the <a href="https://monicanagent.github.io/cypherpoker.js/web/0.5.0/CypherPokerUI.html#getTemplateByName"><code>CypherPokerUI.getTemplateByName</code></a> function which returns a reference to this template.

###### <a id="index.json_target" name="index.json_target">target</a>

The `target` is a jQuery-style selector specifying where this template will be placed in the main <a href="#index.html"><code>.../web/index.html</code></a> file when it's built. Some selectors may specify elements that have not been created yet; these are usually other templates which are built first in order to contain the dynamic children.

###### <a id="index.json_append" name="index.json_append">append</a>

Specifying `append` as true causes the associated template file to be automatically appended to the <a href="#index.json_target"><code>target</code></a> element as soon as it's loaded. If false, the template must be retrieved using <a href="https://monicanagent.github.io/cypherpoker.js/web/0.5.0/CypherPokerUI.html#getTemplateByName"><code>CypherPokerUI.getTemplateByName</code></a> and appended manually.

###### <a id="index.json_hidden" name="index.json_hidden">hidden</a>

If the `hidden` property is true, the template is built with the `hidden` attribute added so that it doesn't appear when it's appended to the <a href="#index.json_target"><code>target</code></a> element. The <a href="https://monicanagent.github.io/cypherpoker.js/web/0.5.0/CypherPokerUI.html#show">CypherPokerUI.show</a> function can be used to subsequently show it.

### <a id="templates" name="templates">.../web/templates/*.html</a>

The files in the [.../web/templates](https://github.com/monicanagent/cypherpoker.js/tree/master/src/web/templates) folder are HTML snippets. That is, they're not full HTML documents with `<html>`, `<head>`, and `<body>` tags but rather just `<div>` tags that contain content.

Note that each template file must contain _one and only one_ parent `<div>` much like a HTML document's `<html>` tag. However, a number of child `<div>` tags may appear within each template file's parent `<div>` and in some cases these children represent sub-templates.

While contents of templates are generally static (they don't change while the application is running), a number of template files contain <a href="#metatags"><code>metatags</code></a> which are dynamically replaced with runtime-specific information. In addition, some templates automatically insert contents into tags with specific `id` attributes rather than using metatags (this is legacy behaviour that should be standardized in future versions).

As a general rule, while they can be repositioned and re-styled, any tags that have an `id` attribute should not have that attribute changed since the user interface most likely depends on them.

The following list of template files may change as CypherPoker.JS is updated. Be sure to check here often for changes.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/accountCreate.html">accountCreate.html</a>

Contains the new account creation form that's shown when the user clicks on the **CREATE NEW ACCOUNT** button in the _accountLogin.html_ template.

The `<span id="accountBalance" ...` tag is automatically updated with the balance of the selected account.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/accountLogin.html">accountLogin.html</a>

Contains the login form displayed to the user when the application starts up or when the user has logged out.

The `<span id="accountBalance" ...` tag is automatically updated with the balance of the selected account.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/accountManage.html">accountManage.html</a>

Contains the account management form displayed to the user when the player selects **Manage Account** from the main menu.

The `<span id="accountBalance" ...` tag is automatically updated with the balance of the selected account.

The `%account_address%` metatag displays the account address selected in the `accountLogin.html` template.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/firstRun.html">firstRun.html</a>

Contains a welcome message and button displayed to the user when the application is run for the first time (when no stored account exists).

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/game.html">game.html</a>

Contains the main game user interface.

The `<div id="publicCards" ...` tag is a container for dealt public / community cards.

The `<div id="privateCards" ...` tag is a container for dealt private / hole cards.

The `<span id="totalBet" ...` tag contains the player's total bet for the game / hand.

The `<span id="balance" ...` contains the player's contract / game balance (not their total account balance).

The `<span id="potAmount" ...` tag contains the total pot contributions by all players.

The `<span id="timeoutAmount" ...` tag contains the remaining time that a player has to make an action before the time out.

The `<div id="handHistory" ...` tag contains rendered copies of the _handHistoryItem.html_ template displaying completed hands / games.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/handHistoryItem.html">handHistoryItem.html</a>

Contains the best / winning hand of a previously completed hand / game.

The `%header%` metatag contains the header text displayed in the template (e.g. "Best hand:").

The `%handName%` metatag contains the name of the associated winning / best hand (e.g. "Full House").

The `%handOwner%` metatag contains the private ID of the player to whom the associated winning / best hand belonged.

The `div id="handHistoryItemCards" ...` tag contains the graphics of the winning / best cards of the game / hand.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/help.html">help.html</a>

This is a lengthy template containing help content for a variety of user interface elements (usually displayed via their associated "?" buttons). Child elements are kept individually hidden unless displayed.

In the `<div id="about" ...` tag, the `%appTitle%` metatag is replaced with the application name and version (e.g. "CypherPoker.JS 0.5.0"), the `%runtime%` metatag is replaced with brief information about the host runtime environment (e.g. "web"), the `%runtimeDetails%`contains detailed information about the host runtime environment, and the `%databaseInfo%` metatag contains information about the database (if available).

The `<div id="new_account_btc_test3" ...` and `<div id="new_account_btc" ...` tags contain sub-templates displayed when a new account is created. These sub-templates contain the `%address%` metatag which is replaced with the newly-created account address. The `%depositfee%` metatag displays the deposit fee to be deducted from a player deposit to the account.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/joinedTableStatus.html">joinedTableStatus.html</a>

Contains status information about a table that was just created or to which a join request was made.

This template contains the `%tableName%` metatag displaying the name of the table as specified by the table owner / creator.

The `%tableID%` metatag displays the randomized table ID for the table.

The number of players that have joined the table is displayed in the `%joinedPlayers%` metatag and the total number of players required for the table is shown in the `%totalPlayers%` metatag.

A custom message for the cancel button is shown by the `%cancelButtonPrompt%`, which differs if the player has created the table or joined it.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/lobby.html">lobby.html</a>

The lobby template contains the form elements used to either create a table / game or join one. Typically it's displayed when the player has selected an account and clicked "USE ACCOUNT" in the `accountLogin.html` template.

In the lobby template the `<div id="tableList" ...` tag contains copies of the `tableButton.html` template representing tables advertised by other players that are available to join.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/lobbyConfirm.html">lobbyConfirm.html</a>

The lobby confirmation template contains warnings to the player wishing to return to the lobby (**Main Menu** -> **Game Lobby**) if there's a possibility that information or funds will be lost.  Each of the sub-templates represents one of these conditions.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/logOutConfirm.html">logOutConfirm.html</a>

The log out confirmation template contains warnings to the player wishing to log out (**Main Menu** -> **Log Out**).

If the lobby is currently active the `<div id="lobbyActive" ...` sub-template is displayed. If a gane is currently active the `<div id="gameActive" ...` sub-template is displayed. If neither the lobby or a game are currently active the `<div id="standard" ...` sub-template is displayed.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/mainMenu.html">mainMenu.html</a>

This template contains the main menu displayed in the application's upper-left-hand corner.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/postCashout.html">postCashout.html</a>

This template is displayed to the player after a cashout operation (initiated from the `accountManage.html` template), has successfully completed.

The `%txHash%` metatag is replaced with the transaction hash of the cashout.

The `<div id="cashout_btc ...` sub-template is displayed when a Bitcoin mainnet cashout transaction was triggered and the `<div id="cashout_test3" ...` sub-template is displayed for a testnet transaction.

###### <a href="https://github.com/monicanagent/cypherpoker.js/blob/master/src/web/templates/tableButton.html">tableButton.html</a>

This template is appended to the `<div id="tableList" ...` tag of the `lobby.html` template whenever a new, unique table that's available to join is broadcast by a player. It represents a button that can be clicked to request to join the table.

The `%tableName%` metatag displays the name of the table, as specified by the table owner / creator.

The `%currencyType%` metatag displays the allowable cryptocurrency type for the table (players must use this type of account in order to join).

The `%currencyNetwork%` metatag displays the allowable cryptocurrency network or sub-type for the table. 

The `%numPlayers%` metatag indicates the number of players required for the table.

The `%buyInAmount%` metatag displays the buy-in amount required to join the table. This amount is in the smallest denomination for the associated cryptocurrency (e.g. satoshis if Bitcoin).

The `%bigBlind%` metatag indicates the amount to be automatically posted by the big blind when the game begins. Like the buy-in amount, this value is in the smallest denomination for the cryptocurrency being used.

The `%smallBlind%` metatag indicates the amount to be automatically posted by the small blind when the game begins. Like the buy-in amount, this value is in the smallest denomination for the cryptocurrency being used.

A %timeout% metatag shows the number of seconds that must elapse without an action by the designated player before they time out.

The `%tableOwnerPID%` metatag displays the private ID of the table owner / creator.

### <a id="metatags" name="metatags">metatags</a>

Metatags are special data delimiters contained in some templates that are dynamically replaced with information by the `CypherPokerUI` class. They're denoted by a case-sensitive name surrounded by percent signs. For example: `%handName%` (found in `handHistoryItem.html`), is dynamically replaced with the name winning / best hand.

Currently all metatags are specific to their templates. However, as CypherPoker.JS is updated some _global_ (i.e. applicable to any template) metatags may become available so be sure to check this wiki regularly for any changes.

Additionally, some templates use container metatags with specific `id` attributes rather than metatags to contain data. This is usually legacy functionality and will be phased out in the future; in other words, _only_ metatags will be used.
