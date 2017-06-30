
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


### See Also

* [Permissions](https://github.com/yamamushi/du-discordbot/wiki/Permissions)
* [Ranks](https://github.com/yamamushi/du-discordbot/wiki/Ranks)
* [User Permission Commands](https://github.com/yamamushi/du-discordbot/wiki/User-Permission-Commands)
* [Channel Permissions](https://github.com/yamamushi/du-discordbot/wiki/Channel-Permissions)