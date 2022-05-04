## config.json
- bot_name ➜ the name from the bot _**string**_
- main_color ➜ the color used in embeds _**hex color (#000000)**_
- auth_token ➜ your bot's token _**string**_
- botperms_role ➜ this role can do all admin commands from the bot _**discord role id**_
- prefix ➜ the prefix _**string**_
- logs ➜ enable logs _**boolean**_
- credits ➜ disable the credits _**boolean**_

### status
(the status from the bot)
- enabled ➜ enable status _**boolean**_
- type ➜ set the status type _**string (PLAYING | LISTENING | WATCHING | CUSTOM)**_
- text ➜ set the status text _**string**_

### system
(the configuration for the ticket system)
- ticket_channel ➜ channel where you are going to set `!ticket msg` _**discord channel id**_
- max_allowed_tickets ➜ the maximum allowed tickets per person _**number**_
- enable_DM_Messages ➜ enable DM messages _**boolean**_
- enable_category ➜ enable category _**boolean**_
- ticket_category ➜ the category id _**discord category id**_
- has@everyoneaccess ➜ when enabled everyone has acces to the tickets _**boolean**_
- member_role ➜ this role doesn't have access to tickets _**discord role id**_
- enable_transcript ➜ enable the transcript _**boolean**_
- transcript_channel ➜ the transcript channel id _**discord channel id**_

### messages
(general, dm, ticket)
- nopermissions ➜ the message when someone doesn't have permissions _**string**_
- alreadyCreated ➜ if you have too much tickets open _**string**_
- newTicket ➜ when you create a new ticket _**string**_
- closeTicket ➜ when you close a ticket _**string**_
- newTicketEmbed ➜ the first message in the ticket channel _**string**_

### layout
(ticketEmbed, ticketMsg, transcript)

**WARNING:** `transcript` doesn't have all the options
- customColorEnabled ➜ custom embed color enabled _**boolean**_
- customColor ➜ the custom color _**hex color (#000000)**_
- footerEnabled ➜ custom footer enabled _**boolean**_
- footer ➜ the custom footer _**string**_
- thumbnailEnabled ➜ custom thumbnail enabled _**boolean**_
- thumbnailURL ➜ the image _**string**_

### options
(per ticket)

**WARNING:** color is not needed when `isURL` is `true`
- enabled ➜ enable this ticket _**boolean**_
- icon ➜ the button emoji _**emoji or custom emoji**_
- description ➜ ticket description _**string**_
- name ➜ ticket name _**string**_
- channel_prefix ➜ ticket prefix _**string**_
- color ➜ button color _**string (red|green|blue|gray|none)**_
- isURL ➜ create link to a website instead of a normal ticket _**boolean**_
- url ➜ the website to go to _**string**_

## thanks for using open ticket
I didn't know that open ticket was going to be used so much. I will be creating more updates in the future!

If you have an idea for new updates you can always say it in my discord server!

open-tickets v1.3.2

# config for v1.4.0 beta
> ⚠️ This is the new config file! ⚠️ 
> 
> So don't use this yet