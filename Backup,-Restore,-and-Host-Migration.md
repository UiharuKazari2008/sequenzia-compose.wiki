<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

**Please ensure that all jobs are completed and there are no pending actions in the MQ**

# Backup
1. Stop, Start, Backup, Remove
```shell
docker compose stop
docker compose up database -d
docker exec -it sequenzia-compose-database-1 sh /backup.sh
docker compose down
```
The database will be placed in `common/data/backup`

# Restore
1. Initialize the database
```shell
mkdir -p common/data/backup
docker compose up database
```
2. Wait for the database to be configured and stop `CTRL+C`
3. Copy the database file to `common/data/backup` as is
4. Load the database
```shell
docker exec -it sequenzia-compose-database-1 bash
bzip2 -d /backup/database-*
mysql -uroot -p"$MYSQL_ROOT_PASSWORD" kanmi_system < backup/database-*
exit
```
5. Start Services
```shell
docker compose up
```