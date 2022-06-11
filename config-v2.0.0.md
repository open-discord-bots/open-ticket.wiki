# config for v2.0.0
## main config
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|bot_name|yes|boolean|/|The name of the bot.|
|main_color|yes|string (hex color)|/|The color used in most of the embeds.|
|server_id|no (recommended)|string (server id)|/|The server id to create slash commands in.|
|auth_token|yes|string (token)|/|Your bot's token.|
|main_adminroles|yes (at least 1)|string array (role id's)|/|Your bot's token.|
|prefix|yes|string|/|The prefix in text commands.|
|logs|no|boolean|/|If you want logs in the console.|
|~~language_file~~|no|~~string~~|~~/~~|**NOT WORKING YET!**|
|credits|no|boolean|/|Open Ticket credits in embeds. (please leave this on! 😄)|

## status
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|enabled|no|boolean|/|Enable the status from the bot.|
|type|no|string|PLAYING, LISTENING or WATCHING|The type of status.|
|text|no|string|/|The text in the status.|

## system
| Name | Required | Type | Choose from | Information |
|-|-|-|-|-|
|ticket_channel|no|string (channel id)|/|The id of the channel where you want to put the ticket msg.|
|max_allowed_tickets|yes|number|1 up to infinite|The maximum amount of open ticket per user.|
|enable_DM_Messages|no|boolean|/|enable dm messages when an action is done.|
|has@everyoneaccess|no|boolean|/|Can everyone acces a ticket (for testing).|
|member_role|yes|string (role id)|/|This role can't access tickets.|
|enable_transcript|no|boolean|/|enable transcripts in the server.|
|enable_DM_transcript|no|boolean|/|enable transcripts in DM.|
|transcript_channel|only when "enable_transcript" is true|string (channel id)|/|the channel to send transcripts to.|

# more comming soon
I don't have much time, but i will work on this in the future!