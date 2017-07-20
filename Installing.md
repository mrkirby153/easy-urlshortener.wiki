# Requirements
* PHP >= 5.6.4
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* Composer
* NodeJS (asset compilation)
* MySQL/MariaDB Database

# Downloading
Clone (with the below command) or [download](https://github.com/mrkirby153/easy-urlshortener/archive/master.zip) the repository
```
git clone https://github.com/mrkirby153/easy-urlshortener.git
```
# Installing
1. Navigate to where you downloaded the URL shortener
2. Install composer dependencies by running `composer install --no-dev`
3. Install node dependencies by running `npm install`
4. Generate the encryption key by running `php artisan key:generate`
5. Copy `.env.example` to `.env`
# Database configuration
1. Set `DB_HOST` in `.env` to your Database Host (Most often `127.0.0.1`)
2. Set `DB_PORT` in `.env` to the port your database is running on (Usually `3306`. Don't change unless you know what you're doing)
3. Set `DB_DATABASE` in `.env` to the database you wish to use
4. Set `DB_USERNAME` and `DB_PASSWORD` in `.env` to the database user's Username and Password
5. Run `php artisan migrate` to create the database tables.
# Compiling Assets
Before you can run the URL shortener, you must compile the assets yourself.
1. Run `npm run prod` in the root folder to compile the assets needed for the program to run.

# Apache Configuration
```
<VirtualHost *:80>
  ServerName $YOUR_SERVER_DOMAIN
  DocumentRoot "$PATH_TO_INSTALL_LOCATION/public"
  <Directory "$PATH_TO_INSTALL_LOCATION/public">
    AllowOverride all
  </Directory>
</VirtualHost>
```
# Nginx Configuration
```
server {
    listen 80;

    server_name $YOUR_SERVER_DOMAIN;

    root $PATH_TO_INSTALL_LOCATION/public;
    index index.php index.html index.htm;

    location / {
         try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        try_files $uri /index.php =404;
        fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```
# Creating an admin account
For security reasons, admins can only be promoted through the database directly.

To promote a user to an administrator (view and delete all URLs) set the `admin` column to `1` in the `users` table.