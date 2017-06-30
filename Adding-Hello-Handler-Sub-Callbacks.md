
You may be wondering, "I've got a handler ready but how do I prompt for user input?". Well _du-discordbot_ has a callback handler built for this purpose. It's rough, but don't worry it's not the worst thing in the world.

Open up wherever you saved your HelloHandler, and lets modify that to look like this:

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
	
	// If the message read is "hello" reply in the same channel with "Hi!"
	if m.Content == cp + "hello" {
		s.ChannelMessageSend( m.ChannelID, "Hi!")
	}
	if m.Content == cp + "prompt" {
	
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


Now back in `main_handler.go`, we'll update the section you changed before to look like the following:

```go
    // Add new handlers below this line //
    
    // Here we add the global callback_handler as needed by HelloHandler 
    // If you get errors registering sub callbacks, make sure you've 
    // Constructed the parent handlers appropriately.
    hello := HelloHandler{conf: h.conf, callback: h.callback}
    h.dg.AddHandler(hello.Read)
    
```


Now when a user enters (for example) `~prompt`, they will get prompted for input (Y or N in this example). The callback will get queued, and be triggered the next time that user talks in the channel. 

These callbacks will be reset when the bot is restarted, so no need to worry about prompts sticking around in the queue for eternity.
 
### See Also

* [Adding Hello Handler To The Command Registry](https://github.com/yamamushi/du-discordbot/wiki/Adding-Hello-Handler-to-Command-Registry)