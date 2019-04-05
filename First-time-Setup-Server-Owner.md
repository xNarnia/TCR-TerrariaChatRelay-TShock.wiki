## Getting Started
Installing TerrariaChatRelay (or TCR for short) is very simple as installing the required mods and starting up your server. Only the server is required to download and install this mod. If you try to run the mod from in-game using Terraria.exe, it will automatically be disabled.

**This mod will only run from a server console. You must use tModLoaderServer.exe.**

In order to install TCR, you will need to download the following.
* TerrariaHooks.tmod
* TerrariaChatRelay.tmod

## Mod Config
When you initialize your server, a new configuration file called TerrariaChatRelay.json will be generated in your Mod Configs folder. In here, you will find useful flags for enabling and disabling different features, as well as entire relays. 

Below is a sample of the default configuration.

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

You will be required to make changes to the config in order to begin using the TerrariaChatRelay. Configure the flags appropriately, then restart your server. Your changes will take effect upon reloading then you're done!