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
