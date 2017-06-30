
 **By Default channel permission commands are allowed by smoderators and above**

The command registry is an internal permissions system for commands, which allows for limiting their usage as configured.

Permissions on commands can be registered in one of three ways:

| Permission | Description | Notes |
| ---------- | ----------- | ----- |
| botlog | Sets the channel to serve as the bot log channel | Unique Flag |
| permissionlog | Sets the channel to serve as the permission log channel | Unique Flag |
| banklog | Sets the channel to serve as the bank log channel | Unique Flag |
| hq | Sets the channel to serve as the hq channel | Unique Flag, Can only be set by owner |
| groups | restricting a command's usage to specific groups | |
| users | restricting a command's usage to specific users | |



The three whitelist permissions can be managed with the following commands:

| Command       | Description   | Example Usage  |
| ------------- | ------------- | -------------  |
| channel info | Displays permission info about the channel | channel info #general |
| channel group | Manages the group settings of the channel | channel group add admin #admin-channel |
| channel set | Sets a flag on the channel | channel set botlog #bot-channel |
| channel unset| Unsets a flag from the channel | channel unset botlog #general |



### See Also

* [Permissions](https://github.com/yamamushi/du-discordbot/wiki/Permissions)
* [Ranks](https://github.com/yamamushi/du-discordbot/wiki/Ranks)
* [User Permission Commands](https://github.com/yamamushi/du-discordbot/wiki/User-Permission-Commands)
* [Command Permissions](https://github.com/yamamushi/du-discordbot/wiki/Command-Permissions)
 