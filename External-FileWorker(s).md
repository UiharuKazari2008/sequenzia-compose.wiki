<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

You can setup an external or remote FileWorker to upload files from another host or on a host with more power.

# Enable External Access
You will need to start your main server with external access enabled. **This will expose the database and MQ ports, You are responsible for applying host firewall rules and or setting up a VPN/LANTIS Uplink**<br/>

Start Sequenzia with External Access:
```shell
./sequenzia mode append external
./sequenzia start
```
- If you want to enable a SMB share you can use `./sequenzia mode append "external samba"` (Not available for Windows users)
Ports:
* 3306 (MySQL)
* 5672 (MQ)
* Optional - `15672`, this is the MQ Web Interface that can be used to configure shovels and debug

# Setup Configuration File
1. Follow the "Prerequisites" and "Download the Compose Scripts" on the new host 
2. Modify the environment file in `common/config/user-config.env`
  - Replace `hostname` with the IP, FQDN, or localhost if your running LANTIS locally
  - Add port numbers if they are not the default
  - `SYSTEM_NAME` should be unique
  - **Windows Users** change `CHOKIDAR_USEPOLLING` to true
Create a config file in `common/config/user-config.json`
```env
SYSTEM_NAME='DOCKER-B'
DATABASE_HOST='hostname'
MQ_HOST='hostname'
WAIT_HOSTS='hostname:3306, hostname:5672'
CHOKIDAR_USEPOLLING=false
```
3. Modify the user configuration in `common/config/user-config.json`
```json
{
  "PickupFolder": false
}
```

# Start the FileWorker
```shell
./sequenzia mode fileworker
./sequenzia start
./sequenzia logs
```
![image](https://user-images.githubusercontent.com/15165770/178759066-9a4e43a5-cec2-4a27-9978-f3174f9e3e43.png)<br/>

If the fileworker is operating, you should see the watch folders populate in `common/data/upload` and can start uploading files.