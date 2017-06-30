
_du-discordbot_ uses an internal permission system for group assignment. 

Users are separated into groups that match the basic permissions system of the discord the bot was built for (see: [Discord](https://github.com/yamamushi/du-discordbot/wiki/About#dird)). 

Commands, likewise, can be registered with the command registry along with a permission level (defaults to "_citizen_")

If a command is run that is in the registry (the command registry is an extra feature that is not necessary when registering callbacks see: [Adding Commands](https://github.com/yamamushi/du-discordbot/wiki/Adding-Commands)), it will validate that a user has access to that command corresponding to their group, and return true or false. 
 
 The outcome of that check will determine the result of the attempted command. 
 
 tl;dr - _The things check the DB for permissions_

### Ranks

| Command       | Description   | Notes  |
| ------------- | ------------- | ------------- |
| owner | Configured owner of the bot, not the discord.  | Cannot be currently assigned |
| admin | Bot Administrators | |
| smoderator | Bot Senior Moderators  | |
| moderator | Bot Moderators | | 
| editor | Editors | -planned- |
| agora | Fans who make things | -planned- | 
| streamer | Streamers (Twitch/etc.) | -planned- | 
| recruiter | Recruiters | -planned-  | 
| citizen | Discord Citizen | All users whom the bot has seen speak have this role. |

### User Permission Commands

| Command       | Description   | Example Usage  |
| ------------- | ------------- | ------------- |
| promote | Promotes a user to the selected group  | ~promote @yamamushi admin |

