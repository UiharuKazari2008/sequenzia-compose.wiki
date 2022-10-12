<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

If you want to upload to Sequenzia from multiple sites or instances, you would want to setup another Framework + MQ locally on each site.<br/>

**NOTICE: If you just to run another FileWorker within the same site then you will want to enable external access and use the 'External Database' guide to configure, Then just start the FileWorker on that host.<br/>This guide only applies if you are attempting to upload from completely separate locations/sites/cloud zones.**

# Enable External Access
You will need to start your main server with external access enabled. **This will expose the database and MQ ports, You are responsible for applying host firewall rules and or setting up a VPN/LANTIS Uplink**<br/>

Start Sequenzia with External Access:
```shell
./sequenzia start external
```
**You must add `external` to the end of all Start, Stop, Reset, Restart commands, Later versions will save your last operation mode.**<br/>
Ports:
* 3306 (MySQL)
* 5672 (MQ)
* Optional - `15672`, this is the MQ Web Interface that can be used to configure shovels and debug

# Configure the Site
1. Follow the "Prerequisites" and "Download the Compose Scripts" on the new host 
2. Modify the environment file in `common/config/user-config.env`
  - Replace `hostname` with the IP, FQDN, or localhost if your running LANTIS locally
  - Add port numbers if they are not the default
  - `SYSTEM_NAME` should be unique
```env
SYSTEM_NAME='SITE-B'
DATABASE_HOST='hostname'
DATABASE_NAME='kanmi_system'
DATABASE_USERNAME='kanmi'
DATABASE_PASSWORD='PAssword'

WAIT_HOSTS='hostname:3306, mq.backend.acr:5672'
```
3. Modify the user configuration in `common/config/user-config.json`
  - **The following MUST be added otherwise the systems will fight with each other!**
  - Home guild should match your main instance
```json
  "DiscordHomeGuild": "991736826568134797",
  "Discord_Upload_Only": true
```
# Start Uploader
Start Kanmi as Core + FileWorker:
```shell
./sequenzia start uploader
```

# Enable Insights
You can enable Insights for other sites running the following commands from `#console`<br/>
```
juzo SITE-B status enable #dashboard
```
<img width="495" alt="Screen Shot 2022-10-12 at 01 41 08" src="https://user-images.githubusercontent.com/15165770/195259362-1df14da6-4927-4d57-b88c-b94d1946355a.png"></img><br/>
You can configure `Discord_Insights_Custom_Image_URL` in `user-config.json` to set a custom footer image for this site

# Multiple FileWorkers
Other FileWorkers on the same site can be configured by using the main instances SQL server and the new sites MQ. Refer to `External MQ or SQL Database` for configuration.