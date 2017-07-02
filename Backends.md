Backends is only used for stats storage. The backend has two options. The sql option and the file option.

# Contents
* [Changing the backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#changing-the-backend)
* [The file backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#the-file-backend)
  * [How to configure the file backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#how-to-configure-the-file-backend)
* [The sql backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#the-sql-backend)
  * [How to configure the sql backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#how-to-configure-the-sql-backend)

## Changing the backend
Changing the backend is quite easy. Just by changing this:
```yml
Backend: file
```
To this:
```yml
Backend: sql
```
Will force the plugin to read the sql information:
```yml
sql:
  Uri: localhost/exampledb
  Port: 3306
  User: username
  Password: password
```

## The file backend
The file backend stores all the stats for all the players inside of one file. This is recommended for servers that is not running multiple game servers for FlyingSheep.

### How to configure the file backend
The file backend directory can be changed if you wish, but it's not necessary. It looks like this:
```yml
file:
  Directory: stats.yml
```

## The sql backend
The sql backend stores all the stats inside one database. This is recommended for servers that is running multiple game servers for FlyingSheep. However if you don't know how to connect a database to a plugin you can read the section below.

### How to configure the sql backend
The sql backend can be a bit frustrating to setup, but with this steps you should be good!

Bellow is the configuration section for the sql backend:
```yml
sql:
  Host: example_host.com
  Database: example_database
  Port: 3306
  User: example_username
  Password: example_password
```
| Node           | Description
| -------------- | -----------
| ```Host```      | Database host is the host of the database. If this won't work try the ipadress for the host instead.```
| ```Database```     | The name of the database.
| ```Port``` | The port is usually 3306 for mysql. Change it if you have another one.
| ```User``` | Your username for the database user.
| ```Password``` | Your password for the database user.