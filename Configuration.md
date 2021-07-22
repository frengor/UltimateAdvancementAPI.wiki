
# UltimateAdvancementAPI config - config.yml

* [Disable vanilla advancements](./Configuration#disable-vanilla-advancements)
* [Database type](./Configuration#database-type)
* [SQLite database file](./Configuration#sqlite-database-file)
* [MySQL settings](./Configuration#mysql-settings)
* [Database](./Configuration#mysql-settings)


***
## Disable vanilla advancements
Whether to disable every vanilla advancement.
NB: This will make players lose their progress on vanilla advancements (because their are being disabled).
Also, a bunch of lines will print on the console every time a player joins. Just ignore them.  
Values:  
* true
* false

example:
```yaml
disable-vanilla-advancements: false
```
***
## Database type
Set the storage used by the api.  
Values:  
* SQLite
* MySQL

example:  
```yaml
storage-type: SQLite
```
***
## SQLite database file
Used when storage-type is "SQLite"  
Values: "filename.db"

example:
```yaml
sqlite:
    file: "database.db"
```
***
## MySQL settings
Used when storage-type is "MySQL"
* username - the username to be used
* password - the password to be used
* databaseName - the database which should be used by the plugin
* host - the host to be used for the database
* port - the port to be used with the host 
* poolSize - Sets the maximum size of the MySQL connection pool. Basically this value will determine the maximum number of actual connections to the database backend. More information about determining the size of connection pools can be found here:
https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
* connectionTimeout -

example:
```yaml
mysql:
  username: "root"
  password: ""
  databaseName: "advancements"
  host: "127.0.0.1"
  port: 3306
  advanced-settings:
    # Set these only if you know what you're doing
    poolSize: 5
    connectionTimeout: 6000
```


## Database Configuration
If you are using the plugin version, you have to select the type of db in the config.
Instead if you are using the shedeable version:

	        @Override
		public void onEnable() {

			//if you want to the enable SqlLite
			main.enableSQLite(new File(AdvancementPlugin.getInstance().getDataFolder(), "sqlLiteDbName.db"));

			//if you want to the enable MySql
			main.enableMySQL("username", "password", "databaseName", "host", port, poolSize, connectionTimeout);
			
		}