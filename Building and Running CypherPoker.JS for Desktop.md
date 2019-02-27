The desktop ([Electron](https://electronjs.org/)) version of CypherPoker.JS is available for Windows, macOS, and Linux. This wiki page describes how to build and manually (from the command line), launch the application.

### Building CypherPoker.JS for Desktop

Building the application for your current platform is as simple as following these five steps:

##### 1. Install Node.js (_required to build the software and its dependencies_)

Download and install the latest version of Node.js from here:<br/>[https://nodejs.org/en/download/](https://nodejs.org/en/download/)<br/><br/>
You can also install Node.js from the command line:<br/>[https://nodejs.org/en/download/package-manager/](https://nodejs.org/en/download/package-manager/)<br/><br/>

##### 2. Install Python 2.7 (_required to build some native binaries_)

Download and install Python v2.7 for Windows or macOS from here:<br/>[https://www.python.org/download/releases/2.7/](https://www.python.org/download/releases/2.7/)<br/><br/>
On Linux systems Python v2.7 may already be installed. To check your version, and to install if necessary, visit:<br/>[https://docs.python-guide.org/starting/install/linux/](https://docs.python-guide.org/starting/install/linux/)<br/>

_(note that newer versions of Python usually cause fatal errors during the build process!)_<br/><br/>

##### 3. Get and extract the source code

**a)** Download a ZIP archive of the repository from here: [https://github.com/monicanagent/cypherpoker.js/archive/master.zip](https://github.com/monicanagent/cypherpoker.js/archive/master.zip)<br/><br/>
...or click on the green "_Clone or Download_" button on the repository homepage to either download the ZIP file or clone it to your desktop using something like [GitHub Desktop](https://desktop.github.com/): [https://github.com/monicanagent/cypherpoker.js](https://github.com/monicanagent/cypherpoker.js)<br/><br/>
**b)** If you downloaded the ZIP file, unzip it now to a folder named "_cypherpoker_" on your desktop (Windows or macOS), or in your "_home_" folder (Linux). The folder name and location aren't requirements, just make
sure that you replace your custom path and folder name with the defaults in step 4 below.<br/><br/>

##### 4. Build the Application and its Dependencies

Note that the commands below differ slightly depending on if you've downloaded a ZIP archive of the project or if you've cloned the repository.

##### On Windows
**a)** If you downloaded a ZIP archive of the project:<br/><br/>
[Open a command prompt](https://www.wikihow.com/Open-the-Command-Prompt-in-Windows) and type:<br/>
<code>cd %USERPROFILE%\Desktop\cypherpoker\cypherpoker.js-master\src\desktop</code><br/>
...or...<br/>
<code>cd c:\Users\\(USER_NAME)\Desktop\cypherpoker\cypherpoker.js-master\src\desktop</code><br/>
...where <code>(USER_NAME)</code> is your [windows user name](https://www.windows-commandline.com/current-logged-in-user-name-command/).<br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a command prompt](https://www.wikihow.com/Open-the-Command-Prompt-in-Windows) and type:<br/>
<code>cd %USERPROFILE%\Desktop\cypherpoker\trunk\src\desktop</code><br/>
...or...<br/>
<code>cd c:\Users\\(USER_NAME)\Desktop\cypherpoker\trunk\src\desktop</code><br/>
...where <code>(USER_NAME)</code> is your [windows user name](https://www.windows-commandline.com/current-logged-in-user-name-command/).<br/>
**b)** Then type:<br/>
<code>npm install</code><br/><br/>
##### On macOS
**a)** If you downloaded a ZIP archive of the project:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Mac) and type:<br/>
<code>cd /Users/(USER_NAME)/Desktop/cypherpoker/cypherpoker.js-master/src/desktop</code><br/>
...where <code>(USER_NAME)</code> is [your user name](https://discussions.apple.com/thread/7443049).<br/>
**b)** Then type:<br/>
<code>npm install</code><br/><br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Mac) and type:<br/>
<code>cd /Users/(USER_NAME)/Desktop/cypherpoker/trunk/src/desktop/</code><br/>
...where <code>(USER_NAME)</code> is [your user name](https://discussions.apple.com/thread/7443049).<br/>
<br/>
<br/>**b)** Then type:<br/>
<code>npm install</code><br/><br/>

##### On Linux
**a)**  If you downloaded a ZIP archive of the project:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Ubuntu) and type:<br/>
<code>cd cd ~/Desktop/cypherpoker/cypherpoker.js-master/src/desktop</code><br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Ubuntu) and type:<br/>
<code>cd ~/Desktop/cypherpoker/trunk/src/desktop</code><br/>
<br/>
**b)** Then type:<br/>
<code>npm install</code><br/><br/>


##### 5. Configure the Application

Once all of the dependencies have been installed and built a post-install script will guide you through the initial configuration.<br/><br/>
For most options you can simply type ENTER to choose the default (recommended) option. If you make a mistake or change your mind during the configuration process you'll have the option to re-start at the end.<br/><br/>
You can also launch the post-install script manually by typing:<br/>
<code>npm run-script postinstall</code><br/><br/>
If you'd like to generate Bitcoin HD wallets outside of the configuration process you can use the [newHDWallet utility](https://github.com/monicanagent/cypherpoker.js/blob/master/src/server/utils/newHDWallet.js) (run <code>node newHDWallet</code> or <code>node newHDWallet testnet</code> from the <code>...trunk/src/server/utils</code> folder), or use the web version:<br/>[https://monicanagent.github.io/cypherpoker.js/utils/HDWalletGenerator/](https://monicanagent.github.io/cypherpoker.js/utils/HDWalletGenerator/)

---

### Running CypherPoker.JS for Desktop

##### Windows
**a)** If you downloaded a ZIP archive of the project:<br/><br/>
[Open a command prompt](https://www.wikihow.com/Open-the-Command-Prompt-in-Windows) and type:<br/>
<code>cd %USERPROFILE%\Desktop\cypherpoker\cypherpoker.js-master\src\desktop</code><br/>
...or...<br/>
<code>cd c:\Users\\(USER_NAME)\Desktop\cypherpoker\cypherpoker.js-master\src\desktop</code><br/>
...where <code>(USER_NAME)</code> is your [windows user name](https://www.windows-commandline.com/current-logged-in-user-name-command/).<br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a command prompt](https://www.wikihow.com/Open-the-Command-Prompt-in-Windows) and type:<br/>
<code>cd %USERPROFILE%\Desktop\cypherpoker\trunk\src\desktop</code><br/>
...or...<br/>
<code>cd c:\Users\\(USER_NAME)\Desktop\cypherpoker\trunk\src\desktop</code><br/>
...where <code>(USER_NAME)</code> is your [windows user name](https://www.windows-commandline.com/current-logged-in-user-name-command/).<br/>
<br/>
**b)** Then type:<br/>
<code>npm start</code><br/><br/>

##### macOS
**a)** If you downloaded a ZIP archive of the project:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Mac) and type:<br/>
<code>cd /Users/(USER_NAME)/Desktop/cypherpoker/cypherpoker.js-master/src/desktop</code><br/>
...where <code>(USER_NAME)</code> is [your user name](https://discussions.apple.com/thread/7443049).<br/>
**b)** Then type:<br/>
<code>npm install</code><br/><br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Mac) and type:<br/>
<code>cd /Users/(USER_NAME)/Desktop/cypherpoker/trunk/src/desktop/</code><br/>
...where <code>(USER_NAME)</code> is [your user name](https://discussions.apple.com/thread/7443049).<br/>
<br/>
**b)** Then type:<br/>
<code>npm start</code><br/><br/>

##### Linux
**a)**  If you downloaded a ZIP archive of the project:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Ubuntu) and type:<br/>
<code>cd cd ~/Desktop/cypherpoker/cypherpoker.js-master/src/desktop</code><br/>
<br/>
If you cloned the repository:<br/><br/>
[Open a new terminal window](https://www.wikihow.com/Open-a-Terminal-Window-in-Ubuntu) and type:<br/>
<code>cd ~/Desktop/cypherpoker/trunk/src/desktop</code><br/>
<br/>
<code>npm start</code><br/><br/>

---

### Resolving Installation Issues

If the installation doesn't complete or is somehow corrupted, often the easiest solution is to delete the `desktop/npm_modules` folder and to re-run `npm install`.
