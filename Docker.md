
Launching this bot in docker is fairly straightforward.

1) Clone the repository

```git clone https://github.com/yamamushi/du-discordbot && cd du-discordbot```

2) Configure your configuration file as necessary.

```cp du-bot.conf.example du-bot.conf && vi du-bot.conf```

2) Create the docker container named du-discordbot

```docker build -t du-discordbot .```

3) Start the container with the name _du-discordbot_ and a volume attached to `/du-bot`

```docker run -v $(pwd):/du-bot --name du-discordbot --rm du-discordbot```

4) To stop the container, open another console and run

```docker stop du-discordbot ```