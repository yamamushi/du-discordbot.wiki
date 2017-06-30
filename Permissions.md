_du-discordbot_ uses an internal permission system for group assignment. 

Users are separated into groups that match the basic permissions system of the discord the bot was built for (see: [Discord](https://github.com/yamamushi/du-discordbot/wiki/About#dird)). 

Commands, likewise, can be registered with the command registry along with a permission level (defaults to "_citizen_")

If a command is run that is in the registry (the command registry is an extra feature that is not necessary when registering callbacks see: [Adding Commands](https://github.com/yamamushi/du-discordbot/wiki/Adding-Commands)), it will validate that a user has access to that command corresponding to their group, and return true or false. 
 
 The outcome of that check will determine the result of the attempted command. 
 
 tl;dr - _The things check the DB for permissions_

 **Remember that if you want to enable a command in discord, you have to enable it for the channel and for a user group.**
 
 **Users must belong to this group to run a given command, even if it is enabled for a channel. Therefore it is useful to assign the "citizen" group to a command if you would like everyone to have access to it.**

### Permission Articles

* [Ranks](https://github.com/yamamushi/du-discordbot/wiki/User-Permissions#ranks)
* [User Permission Commands](https://github.com/yamamushi/du-discordbot/wiki/User-Permissions#user-permission-commands)
* [Command Permissions](https://github.com/yamamushi/du-discordbot/wiki/Command-Permissions)
* [Channel Permissions](https://github.com/yamamushi/du-discordbot/wiki/Channel-Permissions)