<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

Sequenzia Randomizer is a Discord bot that will send random images to a discord channel.

# NOTICE
This function is not yet fully implemented or documented yet

# Create the Randomizer application
* Go to [Discord Application](https://ptb.discord.com/developers/applications)
* Click New Application
    * Set a name, Users will see this when they login
    * Set a image
    * Set a description
* Go to Bot
    * Add Bot
    * Click `Reset Token` and Copy Token to a notepad
    * Disable Public Bot

* Add the Bot to your Discord Servers
    * Open a new tab and add the bot to your new data storage server: `https://discord.com/oauth2/authorize?client_id=123456789012345678&scope=bot+applications.commands`<br/>
      - Replace `123456789012345678` with your Application ID<br/>
    * Once Added to the Server, Assign the `🧱 Modules` Role: Server Settings > Roles > Watchdog > Add Members > Select the Bot<br/>
    * If the server is not AuthWare Enabled aka has predefined roles, The bot just needs permissions to create messages and embeds

# Configuration
Update `common/config/user-config.json`
```json
  "Randomizer_Key": "YOUR BOT TOKEN",
```
- Set `Randomizer_Key` to the bot token that you just created

# Restart
```shell
docker compose restart 
```