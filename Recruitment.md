This page documents the commands involved in the recruitment utility, and how the recruitment system is supposed to work. 

# Commands 

| Command       | Description   | Notes  |
| ------------- | ------------- | ------------- |
| help | | |
| new |   |  |
| delete | | |
| admindelete| | |
| setlimit| | |
| forcepost| | |
| info| | |
| validate| | |
| queue| | |
| list| | |
| approve| | |
| deny/reject| | |
| fixads | | |
| fixusers | | |

# Process

A user must have the recruiter role within discord, and then they may run the following command which will result in the bot starting the new recruitment advertisement process by sending the user a direct message.

`~recruitment new` 

After a user has created their advertisement, a notification will be posted to the #recruitment-approvals channel where a moderator will need to approve or deny said application.

There is a UI system that allows for easy application moderation, however, it will also time out after the configured period of time (60 minutes default). 

If an advertisement is not responding to the UI, it can be managed as follows:

```
~recruitment approve <id>
~recruitment deny <id> <reason>
```

Upon rejecting a recruitment manually, a reason will be required which will then be sent to the user. If you provide the word "shadow" as a reason, they will not receive a notification that their ad was rejected.

```
~recruitment deny <id> shadow 
```