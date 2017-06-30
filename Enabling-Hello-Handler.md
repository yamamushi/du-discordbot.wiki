
Cool, we've got a simple handler built, but how do we actually get it to listen to incoming messages?


Open up `func (h *MainHandler) Init() error`, which is defined within ``main_handler.go``, our entry point for adding handlers into our _discordgo_ session.

You will see several examples of handlers being added to the queue, but let's skip those for now and find the line that reads

``// Add new handlers below this line //``

Below this line (obviously), let's create our `HelloHandler` and add it to the _discordgo_ session. 

```go
    // Add new handlers below this line //

    // If you get errors registering handlers, make sure the function
    // Is defined correctly -> func(s *discordgo.Session, m *discordgo.MessageCreate)
    
    hello := HelloHandler{conf: h.conf}
    h.dg.AddHandler(hello.Read)
```

That's it!

After the bot starts up, your handler will be added to the message reader queue, and when it encounters the configured string `~hello`, it will respond appropriately.

### See Also

* [Enabling HelloHandler](https://github.com/yamamushi/du-discordbot/wiki/Enabling-Hello-Handler)
* [Hello Handler Sub-Callbacks](https://github.com/yamamushi/du-discordbot/wiki/Adding-Hello-Handler-Sub-Callbacks)
* [Adding Hello Handler To The Command Registry](https://github.com/yamamushi/du-discordbot/wiki/Adding-Hello-Handler-to-Command-Registry)