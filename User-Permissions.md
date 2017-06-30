## Permissions 

_du-discordbot_ uses an internal permission system for group assignment. 

Users are separated into groups that match the basic permissions system of the discord the bot was built for (see: [Discord](#discord)). 

Commands, likewise, can be registered with the command registry along with a permission level (defaults to "_citizen_")

If a command is run that is in the registry (the command registry is an extra feature that is not necessary when registering callbacks see: [Adding Commands](#adding-commands)), it will validate that a user has access to that command corresponding to their group, and return true or false. 
 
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

### Command Permissions

The command registry is an internal permissions system for commands, which allows for limiting their usage as configured.

Permissions on commands can be registered in one of three ways:

| Permission | Description |
| ---------- | ----------- |
| channels | restricting a command's usage to specific channels | 
| groups | restricting a command's usage to specific groups |
| users | restricting a command's usage to specific users |


The three whitelist permissions can be managed with the following commands:

| Command       | Description   | Example Usage  |
| ------------- | ------------- | ------------- |
| list | Lists the permissions for the chosen command | ~command users list ping |
| add | Adds a permission to the chosen command  | ~command groups add admin ping |
| remove | Removes a permission from the chosen command | ~command channels remove #general ping |


There is an additional command for listing the commands available in your current channel:

| Command       | Description   | Example Usage  |
| ------------- | ------------- | ------------- |
| list | Lists the permissions for the current channel | ~command list |