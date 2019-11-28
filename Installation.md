Install:

Requirements:
- PHP 7.1 or higher
- MySQL (Or other SQL Database servers that works with PHP-PDO)
- Apache or NGinx Server
- SSH Access (Or you will migrate the database by yourself)
- The WebPath is changeable

### Downloading `In your website folder`
```bash
# optionial
cd /var/www

sudo git clone https://github.com/interaapps/pastefy.git
sudo cp env.template.json env.json

# Editing the config
sudo nano env.json
```

### Configuration `env.json`
Before using you have to set up the database!
```json
{
    "databases": {
        "main": {
            "driver": "mysql",
            "username": "USERNAME",
            "password": "PASSWORD",
            "database": "pastefy",
            "server": "localhost",
            "port": 3306
        }
    },
    "Auth": {
        "usingIaAuth": false,
        "returnurl":"https://accounts.interaapps.de/oauth/<ID>",
        "key":"API KEY"
    }
}
```

### Migrating database
`Information` Go to the pastefy folder (Not pastefy/public)
```bash
php cli migrate database Paste
php cli migrate database PastefySessions
php cli migrate database PastefyFolder
```

Or insert it directly `This could be outdated, if you can you should use the first method`
```sql
CREATE TABLE IF NOT EXISTS `paste` (
    `id` VARCHAR(8) UNIQUE  ,
    `title` TEXT  ,
    `content` TEXT  ,
    `password` TEXT  ,
    `folder` TEXT  ,
    `userid` INT  ,
    `encrypted` INT  ,
    `created` DATE  
)
```

```sql
CREATE TABLE IF NOT EXISTS `pastefy_sessions` (
    `id` VARCHAR(8) UNIQUE  ,
    `session_id` TEXT  ,
    `userid` INT  ,
    `user_key` TEXT  
)
```

```sql
CREATE TABLE IF NOT EXISTS `pastefy_folder` (
    `id` VARCHAR(8) UNIQUE  ,
    `title` TEXT  ,
    `userid` INT  ,
    `parent` TEXT  ,
    `created` DATE  
)
```


### Apache Configs
#### Example: /etc/apache2/sites-available
```apache
<VirtualHost *:80>
	#ServerName www.example.com

	ServerAdmin webmaster@localhost
	
        # Your pastefy path with /public  
        DocumentRoot /var/www/pastefy/public

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

        # Added this line
	<directory /var/www/pastefy>
		AllowOverride All
	</directory>
</VirtualHost>
```
`Information` After editing apache files you have to reload apache (`sudo service apache2 reload`)

### Docker

```dockerfile
FROM webdevops/php-apache:7.3

COPY --chown=application . /app
ENV WEB_DOCUMENT_ROOT=/app/public
```
`Run`
```bash
sudo docker build -t pastefy:4.1 .
# Running in background (Remove the -d if you dont want that)
sudo docker run -d -p 80:80 pastefy:4.1
```