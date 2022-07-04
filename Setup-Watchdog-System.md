<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

There is a built-in watchdog bot that can be used for alerts when systems are down, this is typically useful for permanent installations and production deployments with multiple nodes. By default the watchdog is not configured and is only running automatic backups of the database.

# Create the Watchdog application
* Go to [Discord Application](https://ptb.discord.com/developers/applications)
* Click New Application
    * Set a name, Users will see this when they login
    * Set a image, You can use the [Alarm Logo](https://github.com/UiharuKazari2008/kanmi/raw/main/assets/alert.png) image for the application
    * Set a description
* Go to Bot
    * Add Bot
    * Click `Reset Token` and Copy Token to a notepad
    * Disable Public Bot

* Add the Bot to your new Discord Server (Not the community servers)
    * Open a new tab and add the bot to your new data storage server: `https://discord.com/oauth2/authorize?client_id=123456789012345678&scope=bot+applications.commands`<br/>
      - Replace `123456789012345678` with your Application ID<br/>
    * Once Added to the Server, Assign the `🧱 Modules` Role: Server Settings > Roles > Watchdog > Add Members > Select the Bot<br/>

# Configuration
Update `common/config/user-config.env`
```env
WATCHDOG_ENABLE_BOT='true'
```

Update `kanmi-watchdog/config.json`
```json
  "Discord_Key": "YOUR BOT TOKEN",
```
- Set the bot token that you just created

Update `common/config/user-config.json`
```json
  "watchdog_host": "watchdog.kanmi.acr:7950",
  "watchdog_id": "main",
  "Watchdog_Host" : "watchdog.kanmi.acr:7950",
  "Watchdog_ID": "main",
```
- There are 2 because kanmi and sequenzia uses 2 variants of property names

Update `kanmi-watchdog/watchdog.config.json`
```json
{
  "Discord_Alarm_Channel": "#critical channel in Control Center",
  "Discord_Warn_Channel": "#warnings channel in Control Center",
  "Discord_Status": [
    {
      "id": "main",
      "name": "SYS",
      "channel": "watchdog_cpu",
      "header": "⚡",
      "type": "indicator",
      "watchdogs": [
        "Discord-IO-DOCKER-A",
        "Discord-AuthWare-DOCKER-A",
        "FileWorker-DOCKER-A",
        "Sequenzia-DOCKER-A"
      ]
    }
  ]
}
```
- Discord_Alarm_Channel should be the ID of your critical channel
- Discord_Warn_Channel should be the ID of your warnings channel

# Build and Start
```shell
docker compose build --no-cache watchdog
docker compose up 
```
After the system has booted you should see alerts in #warnings and the system status should now show the watchdog<br/>
![image](https://user-images.githubusercontent.com/15165770/177071206-9851b0df-bffe-40df-b0ac-84c9b8618aa8.png)
