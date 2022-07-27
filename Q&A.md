### How to install node.js 16?
You can install the latest version of node.js on their [website](https://nodejs.org/en/download/). You also need `npm`!

### How to install all the npm packages?
If you installed node.js successful, you can run `npm install` in the command prompt and all the required modules will be installed.

### Where is the config file documentation?
You can find it [here](Config-v2.0.0)

### How to start the bot?
If you successfully installed all the npm modules, you can run `npm start`

### Do I need to know discord.js?
Technically not, but it is useful to know if there is an error.

### Do I need to know javascript & node.js?
Only if you want to extend the code!

### Do I need to know json?
Yes it is required for the open ticket config!

### how to create slash commands?
First you need to put your server id in the config (server_id). Then you can run the command `npm run slashEnable`!
Wait until it's finished, and reload your discord! (if you want to delete the commands, you can do that with `npm run slashDisable`

### Why do I get this error?
**Invalid token:**

_Your discord token is not correct, try to look in the config.json file if it's the correct token._

**Privileged intent provided is not enabled or whitelisted:**

_You must enable all the **Gateaway Intents** in the developer panel in the "bot" tab_

## Other errors
**Report other errors to the discord server!**