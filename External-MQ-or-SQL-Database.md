<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

# External Database
* You should be using *Oracle* MySQL
  - If you use Maria you void support as I only plan to support the Oracle version as it has full support for mb4
* You will need to load the base_vXX.sql file (you must modify the username and password at the top of the file) into your server<br/>
  - Or you can backup and restore your database from the embedded server

Modify the environment file in `common/config/user-config.env`
```env
DATABASE_HOST='myhost.com'
DATABASE_NAME='kanmi_system'
DATABASE_USERNAME='kanmi'
DATABASE_PASSWORD='PAssword'
```

Once completed you can remove `database` and its references from the `docker-compose.yaml` file

# External Message Queue
* Create the user in RabbitMQ
Modify the environment file in `common/config/user-config.env`
```env
MQ_HOST='myhost.com'
RABBITMQ_DEFAULT_USER='kanmi'
RABBITMQ_DEFAULT_PASS='PAssword'
```

Once completed you can remove `mq` and its references from the `docker-compose.yaml` file