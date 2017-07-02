Backends is only used for stats storage. The backend has two options. The sql option and the file option.

# Contents
* [Changing the backend](https://github.com/BrosCoding/FlyingSheep/wiki/Backends#the-file-backend)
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