### Information
If you already run DiscordSRV on your server but would like to add IdleBot, you can either:
* make a second Discord Application and have two bots in your Discord server,
* use the same bot token for DiscordSRV and IdleBot and have a number of minor bugs and issues,
* or use the built-in DiscordSRV integration to use both plugins seamlessly.

We recommend the last option, but the first will work just fine. You shouldn't use the second option.
### IdleBot Configuration
To integrate with the DiscordSRV plugin, set `discordSRV` to `true` in the IdleBot config. Once you do this, the `botToken` field will be ignored in the IdleBot config. Instead, IdleBot will use the same bot that you have set up in the DiscordSRV config. Note that you *do* still need to enter a channel ID in the IdleBot config (if you have `publicChannelMessages` set to `false`, you *do not* need to specify a channel ID.

Now, you can [configure the rest of IdleBot as normal](https://github.com/IdleBot-Development/IdleBot/wiki/Config-Options).