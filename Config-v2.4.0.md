# config for v2.4.0
# main config
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|bot_name|yes|boolean|/|The name of the bot.|
|main_color|yes|string (hex color)|/|The color used in most of the embeds (valid color info on separate page).|
|server_id|no (recommended)|string (server id)|/|The server id to create slash commands in.|
|auth_token|yes|string (token)|/|Your bot's token.|
|main_adminroles|yes (at least 1)|string array (role id's)|/|Your bot's token.|
|prefix|yes|string|/|The prefix in text commands.|
|language_file|yes|string|`english`, `dutch`, `romanian`, `french`, `german`, `arabic`, `czech`, `spanish` or `custom`|The language of the bot (if you want to help translate, create a ticket in our server!)|
|credits|no|boolean|/|Open Ticket credits in embeds. (please leave this on! 😄)|

# status
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|enabled|no|boolean|/|Enable the status from the bot.|
|type|no|string|`PLAYING`, `LISTENING` or `WATCHING`|The type of status.|
|text|no|string|/|The text in the status.|

# system
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|ticket_channel|no|string (channel id)|/|The id of the channel where you want to put the ticket msg.|
|max_allowed_tickets|yes|number|1 up to 100|The maximum amount of open ticket per user.|
|enable_DM_Messages|no|boolean|/|enable dm messages when an action is done.|
|has@everyoneaccess|no|boolean|/|Can everyone acces a ticket (for testing).|
|member_role|yes|string (role id)|/|This role can't access tickets.|
|closeMode|yes|string|`normal` or `adminonly`|Can everyone or only admins close a ticket.|
|enable_transcript|no|boolean|/|enable transcripts in the server.|
|enable_DM_transcript|no|boolean|/|enable transcripts in DM.|
|transcript_channel|only when "enable_transcript" is true|string (channel id)|/|the channel to send transcripts to.|

# options
Options is an **array** of values, it can change from type to type

## default options
These options are required in each ticket!
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|id|yes|string (max length = 20)|/|The id of this ticket required in later steps.|
|name|yes|string|/|The name of this ticket, this is used in embeds.|
|description|no|string|/|The description of this ticket, this is used in embeds.|
|icon|no|string (emoji)|all valid emojis|The icon used in buttons & embeds for this ticket.|
|label|no|string|/|The label of the button of this ticket.|
|type|yes|string|`ticket`, `website` or `role`|The type of this ticket, important in later steps.|

## ticket options
These are the options if your **type is "ticket"**!!
They must come **after the default options**!!
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|color|yes|string|`gray`,`blue`,`green`,`red`,`none`|The color of the button from this ticket.|
|adminroles|yes|string array (discord roles)|/|These roles are admins in this ticket.|
|channelprefix|yes|string|/|The prefix of the channel name (before the name).|
|category|no|string (category id)|/|The category for this ticket (leave empty for none).|
|message|only if "enableDMMessage" is "true"|string|/|A message send in dm when you create a ticket.|
|enableDMMessage|no|boolean|/|Enable the message when you create a ticket.|
|ticketmessage|no|string|/|The message in the embed in the start of a ticket.|

## website options
These are the options if your **type is "website"**!!
They must come **after the default options**!!
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|url|yes|string (url)|a valid url|The url that you go to when clicking on the button.|

## role options
These are the options if your **type is "role"**!!
They must come **after the default options**!!
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|color|yes|string|`gray`,`blue`,`green`,`red`,`none|The color of the button.|
|roles|yes|string array (discord roles)|/|These roles are added/removed when clicked.|
|mode|yes|string|`add`, `remove` or `add&remove`|The mode: add = only add the roles, remove = only remove the roles, add&remove = add if you don't have them else remove.|
|enableDMMessage|no|boolean|/|Enable the message when you click on this button.|

# messages
Options is an **array** of values, so everything that is below can stand multiple times in the array!

## values
These options are required in each ticket!
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|id|yes|string (max length = 20)|/|The id of this message required in the discord command.|
|name|yes|string|/|The name of this message, this is the title in the embed.|
|description|yes|string|/|The description of this message, this is the description in the embed.|
|enableFooter|no|boolean|/|Enable the footer (more at "footer" value).|
|footer|only when "enableFooter" is "true"|string|/|The footer in the embed.|
|enableThumbnail|no|boolean|/|Enable the thumbnail (more at "thumbnail" value).|
|thumbnail|only when "enableThumbnail" is "true"|string (url)|valid image url|The thumbnail in the embed.|
|enableColor|no|boolean|/|Use a custom color for this embed, else we use the default color.|
|color|yes|string (hex color)|/|The embed color.|
|options|yes|string array (option id's)|/|An array of option id's to show below this embed.|
|enableTicketsExplaination|no|boolean|/|Show the name & description from the buttons below.|
|enableMaxTicketsWarning|no|boolean|/|Show the warning for maximum allowed amount of tickets.|