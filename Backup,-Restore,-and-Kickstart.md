<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

**Please ensure that all jobs are completed and there are no pending actions in the MQ**

# Backup Database
```shell
./sequenzia backup
```
The database will be placed in `common/data/backup`

# Backup Database to Discord
**FileWorker should be running and configured with a Backup folder, otherwise the backups will go to "#root-fs" and thats public to all users**
```shell
./sequenzia upload
```
The database will be placed in `common/data/backup` as well

# Restore Database
```shell
./sequenzia restore
```
This will restore the latest "database-*" backup in `common/data/backup`

# Export Kickstart
Kickstart is a new feature that will backup all configuration files and the database to a tar ball that can be used for host migration or a full system back and restore.<br/>

**Kickstart files are considered extremely sensitive as they not only contain the database but all keys used to login as the bot and by default access and modify all data. There is no sensitive end-user discord data as Sequenzia will never collect data like that. Protect these files in transit and at rest**<br/>

```shell
./sequenzia export
```
Once completed there will be a new file called "sequenzia-kickstart-XXXX-XX-XX_XX-XX-XX.tar.bz2"

# Import Kickstart
1. Install the server like a normal (omitting all testing and discord configuration)
2. Place the kickstart .tar.bz2 file in the sequenzia-compose folder
3. Run the import command - `./sequenzia import`
4. Once completed, start the server and verify - `./sequenzia start && ./sequenzia logs`