In order to install TerrariaChatRelay, you must install TerrariaHooks. Once you have done that, enable both mods and start up a tModLoaderServer.exe instance.

**This mod will only run from a server console. You must use tModLoaderServer.exe.**

## Mod Config
When you initialize your server, a new configuration file will be generated in your Mod Configs folder. In here, you will find useful flags for enabling and disabling different features, as well as entire relays. Below is a sample of the default configuration.

```json
{
  "ShowChatMessages": true,
  "ShowGameEvents": true,
  "Discord": {
    "Comment": "Get a BOT_TOKEN from https://discordapp.com/developers/applications/",
    "EnableDiscord": false,
    "EndPoints": [
      {
        "BotToken": "BOT_TOKEN",
        "Channel_IDs": [
          0
        ]
      }
    ]
  }
}
```