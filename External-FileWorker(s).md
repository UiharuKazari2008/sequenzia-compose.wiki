<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

You can setup an external or remote FileWorker to upload files from another host or on a host with more power.

# Prerequisites
- Docker and Docker Compose Plugin ([Ubuntu](https://docs.docker.com/engine/install/ubuntu/), [Mac](https://docs.docker.com/desktop/mac/install/), [Windows](https://docs.docker.com/desktop/windows/install/))
- Git (Preinstalled on Linux and Mac, [Windows](https://git-scm.com/download/win))
- Main host allows remote access and has firewall rules open
  - `docker compose -f docker-compose.yaml -f docker-compose-external.yaml up`
  - Ports 3306 and 5672 must be open
  - If you are attempting to access via a cloud installation you should use OpenVPN or a reverse SSH tunnel

# Download the Compose Scripts
```shell
cd ~/
git clone https://github.com/UiharuKazari2008/sequenzia-compose
cd sequenzia-compose
```
or manually download the files:
1. [Download this projects files](https://github.com/UiharuKazari2008/sequenzia-compose/archive/refs/heads/main.zip) and extract them in a place you will be keeping them. Example: Your Documents folder or your home folder.
  - **ANYWHERE BUT YOUR DOWNLOADS FOLDER, DO NOT JUST UNZIP IT AND RUN IT IN YOUR DOWNLOADS FOLDER**
2. Open a terminal (or PowerShell) and go to the directory

# Create Setup Configuration File
Create a config file in `common/config/user-config.json`
```json
{
  "PickupFolder": false
}
```
and update the environment file `common/config/user-config.env`
```env
SYSTEM_NAME='DOCKER-B'
DATABASE_HOST='192.168.100.14'
MQ_HOST='192.168.100.14'
WAIT_HOSTS='192.168.100.14:3306, 192.168.100.14:5672'
CHOKIDAR_USEPOLLING=false
```
* `SYSTEM_NAME` should be unique among hosts
* `DATABASE_HOST` and `MQ_HOST` should be the IP address of the host
* `WAIT_HOSTS` should contain the IP Address of the host, do not change the ports
* **Windows Users** change `CHOKIDAR_USEPOLLING` to true
* Set usernames and password to the correct values if you did not use the defaults

# Start the FileWorker
```shell
docker compose up fileworker
```
![image](https://user-images.githubusercontent.com/15165770/178759066-9a4e43a5-cec2-4a27-9978-f3174f9e3e43.png)<br/>

If the fileworker is operating, you should see the watch folders populate in `common/data/upload` and can start uploading files.<br/>
To start the FileWorker in the background, add `-d` to the up command