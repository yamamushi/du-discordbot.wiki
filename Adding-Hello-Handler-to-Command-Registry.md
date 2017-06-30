 
### Adding Hello Handler To The Command Registry 

It is not required to use the command registry when adding handlers, however if you want to limit your command's usage to specific groups, channels, or users, you will need to register your command accordingly.

Please refer to [Command Permission Commands](#command-permission-commands) for further information about the permission groups and how to manage them from within discord. 

Once again, we're going to use `HelloHandler` as our example Handler, open it up and refer to the following:

```go
package main

import (
	"fmt"
	"strings"
	
	"github.com/bwmarrin/discordgo"
)

type HelloHandler struct {

    callback *CallbackHandler
    conf *Config
	user *UserHandler    
    registry *CommandRegistry
    db *DBHandler
}


func (h *HelloHandler) Read(s *discordgo.Session, m *discordgo.MessageCreate) {

	// Ignore all messages created by the bot itself
	if m.Author.ID == s.State.User.ID {
		return
	}

	// Ignore bots
	if m.Author.Bot {
		return
	}

    // Set our command prefix to the default one within our config file
	cp := h.conf.DUBotConfig.CP
	
	user, err := h.db.GetUser(m.Author.ID)
	if err != nil{
		//fmt.Println("Error finding user")
		return
	}	
	
	// If the message read is "hello", and permissions are valid, reply in the same channel with "Hi!"
	if m.Content == cp + "hello" {
	    if h.registry.CheckPermission("ping", m.ChannelID, user){
            s.ChannelMessageSend( m.ChannelID, "Hi!")
        }
	}
	if m.Content == cp + "prompt" {
	    if h.registry.CheckPermission("prompt", m.ChannelID, user){
            s.ChannelMessageSend(m.ChannelID, "Y or N?")
            
            // CallbackHandler.Watch expects a message, which it could
            // Also use to pass in arguments directly to a callback
            // That needs some setup or other parameters
            // In this example, our sub callback doesn't do anything
            // With the message it receives, so we can leave it blank
            message := "" 
            
            // (callback, uuid, message, session, messagecreate)
            h.callback.Watch( h.Prompt, GetUUID(), message, s, m)	    
	    }
	}
}


// All sub-callbacks MUST have this function signature 
// func( string, *discordgo.Session, *discordgo.MessageCreate)
func (h *HelloHandler) Prompt(message string, s *discordgo.Session, m *discordgo.MessageCreate) {

    // Setup our command prefix
    cp := h.conf.DUBotConfig.CP
    // We want to cancel our command if another one is called by our user
    // We do this to avoid having duplicate/similar commands overrunning each other
    if strings.HasPrefix(m.Content, cp){
        s.ChannelMessageSend(m.ChannelID, "Prompt Cancelled")
        return
    }
	
	// Check 
    if m.Content == "Y" || m.Content == "y" {
        s.ChannelMessageSend(m.ChannelID, "You Selected Yes" )
        return
    }
    if m.Content == "N" || m.Content == "n" {
        s.ChannelMessageSend(m.ChannelID, "You Selected No" )
        return
    }

    s.ChannelMessageSend(m.ChannelID, "Invalid Response")

}

```

In our example above we added three new pointers, one to `user` which is a pointer to the global User Handler, and the other for `registry` as a pointer to the global Command Registry (**not** the Command Handler!). 

We setup and retrieve our **current** user from the database (DB interaction will be a future tutorial) with :
```go
	user, err := h.db.GetUser(m.Author.ID)
	if err != nil{
		//fmt.Println("Error finding user")
		return
	}	
```


For our `hello` command, we have added the necessary function call to the command registry `h.registry.CheckPermission(<command>, <channel>, <user>)` to check whether or not the given command has permission to run in the current channel:

```go
	if m.Content == cp + "hello" {
	    // <command>, <channelid>, <user>
	    if h.registry.CheckPermission("ping", m.ChannelID, user){
            s.ChannelMessageSend( m.ChannelID, "Hi!")
        }
	}
```



Open up `main_handler.go` and scroll down to where you added your `HelloHandler` before, modify it slightly to the following:


```go
    // Add new handlers below this line //
    
    // Here we add the global command registry (h.registry) as needed by HelloHandler
    // As well as the global user handler (h.user) and finally the db handler (h.db).
    // If you get errors registering sub callbacks, make sure you've 
    // Constructed the parent handlers appropriately.
    hello := HelloHandler{conf: h.conf, callback: h.callback, registry: h.registry, user: h.user, db: h.db}
    h.dg.AddHandler(hello.Read)
    
```


Now in `main_handler.go`, scroll down to `RegisterCommands()` and modify it to the following (it may look different as other commands were likely registered between the time of writing and the time you're looking at the file):

```go
func (h *MainHandler) RegisterCommands() (err error) {

	h.registry.Register("follow", "Follow a DU forum user. Updates will be sent via pm", "follow <forum name>")
	h.registry.Register("ping", "Ping command", "ping")
	h.registry.Register("pong", "Pong command", "pong")
	h.registry.Register("hello", "Hello command", "hello")
	h.registry.Register("prompt", "prompt command", "prompt")

	return nil

}
```

`h.registry.Register()` expects 3 arguments:
 
 `Command` - `Description` - `Usage Example`
 
 So in our above example for the `hello` command, we've added the description `Hello command` and the example usage has been set as `hello` (we omit our command prefix here as a rule of thumb).
 
 