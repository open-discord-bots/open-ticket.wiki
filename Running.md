# Open Ticket console commands
These commands can be executed in the console or terminal.
## starting
Use `npm start` to start open-ticket. This is the normal mode.

## clear the database
To clear the database you can use `npm run cleardata`.

WARNING: Do not use this if you have **any tickets open** while running this command, these tickets will not work anymore & **they can cause errors**!

## slash commands
These commands only work if you put the **server_id* correctly in the config.json file!

### enable slash commands
Run `npm run slashEnable` & reload your discord, normally there are slash commands now in your server!

### disable slash commands
Run `npm run slashDisable` & follow the following steps:
1. Run the command you want to delete in discord.
2. You get the message 'This command is now deleted!'
3. There is also a message in the console that says the command is deleted.
4. Reload your discord.