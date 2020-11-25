**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This guide exists to help developers set up a local instance of AnimeThemes.

- [Prerequisites](#prerequisites)
- [Setup](#setup)
  - [Web Server](#web-server)
    - [Apache](#apache)
    - [Nginx](#nginx)
  - [Database](#database)
- [Configuration](#configuration)
- [Installation](#installation)
- [Running](#running)

## Prerequisites

* A webserver such as [Apache](https://httpd.apache.org/download.cgi) or
[Nginx](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/)
* PHP 7.3 or higher and MySQL
* [composer](https://getcomposer.org/download/) for Laravel vendor dependencies
* [Node.js and NPM](https://nodejs.org/en/download/) for Laravel Mix which
provides a fluent API for defining Webpack build steps for Laravel applications
using common CSS and Javascript pre-processors
* [Elasticsearch](https://www.elastic.co/downloads/elasticsearch?latest) driver
for Laravel Scout to provide full-text search to Elequent models

A LAMP stack, such as [XAMPP](https://www.apachefriends.org/download.html), can
also be used to set up Apache, MySQL, and PHP.

**Note:** There is one composer dependency (Laravel Nova) that requires a
license key for installation. Contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) server for the `auth.json`
that will be needed in your project root directory.

## Setup

Clone the repository in the webserver's `htdocs/` or `www/` directory.
```bash
git clone https://github.com/AnimeThemes/animethemes-server.git
cd animethemes-server
```

Copy the contents of the `.env.example` file to a new file `.env`.

### Web Server

#### Apache

To customize your VirtualHost in Apache, replace the blocks in the
`httpd-vhosts.conf` file located in Apache's configuration directory.

For XAMPP, this file is located at
`<XAMPP Installation Directory>/apache/conf/extra/httpd-vhosts.conf`.

```apache
<VirtualHost *:80>
    DocumentRoot "/path/to/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "/path/to/htdocs/animethemes-server/public"
    ServerName animethemes.local
</VirtualHost>
```

#### Nginx

Install `php-fpm` and create a `server` block in your Nginx config with the
desired hostname in the `server_name` directive like the following example:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name animethemes.local;

    root /var/www/animethemes-server/public;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### Database

Create the database for your development environment.

Start MySQL and visit `localhost/phpmyadmin` (or wherever phpMyAdmin is
installed) to create the database `animethemes`. If you don't have phpMyAdmin
installed or choose not to install it, you could also use the `mysql` command
to directly create the database.

In your `.env` file, configure the following for your local database access:

```sh
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=animethemes
DB_USERNAME=root
DB_PASSWORD=
```

## Configuration

In your `.env` file, configure the following:

Specify the server name you configued for the webserver in `APP_URL` and make
sure `APP_ENV` is `local`.

```sh
APP_NAME=AnimeThemes
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://animethemes.local
```

If you have S3 credentials, you can specify them here. Otherwise, you can skip
this step and use the database dumps we will set up later in this guide.

```sh 
AWS_ACCESS_KEY_ID=<Your Access Key Here>
AWS_SECRET_ACCESS_KEY=<Your Secret Key Here>
AWS_DEFAULT_REGION=<Region>
AWS_ENDPOINT=<Endpoint>
AWS_BUCKET=<Bucket>
```

Make sure you specify Elasticsearch as the scout driver for searching and
enable queuing:

```sh
SCOUT_QUEUE=true
SCOUT_DRIVER=elastic
```
Recommended: Set the log channel to rotate daily.

`LOG_CHANNEL=daily`

Recommended: Set the mailer to log so that emails are printed to the logs.

`MAIL_MAILER=log`

Recommended: Disable video streaming. Video cannot be requested without access
tokens.

`ALLOW_VIDEO_STREAMS=false`

Create directory `public/img/grill` and add a grill collection if desired.

## Installation

* Install vendor dependencies with `composer install` in the project root
directory.

* Install node_module dependencies with `npm install` in the project root
directory.

* Execute `npm run dev` in the project root directory to build assets.

* Migrate the database with `php artisan migrate`.

* Import database from wiki dump, which can be found
  [here](https://github.com/AnimeThemes/animethemes-db-dump/).

* Run `<Elasticsearch Installation Directory>\bin\elasticsearch.bat`
  (on Windows) or `<Elasticsearch Installation Directory>/bin/elasticsearch`
  (on Linux or Mac) to launch elasticsearch node.

  If you installed Elasticsearch via a package manager on Linux, you can also
  set it up with SysV `init` or `systemd` and start it.

Run the following commands to set up search indexing with elastic:

```sh
# Create search indices
php artisan elastic:create-index "App\ScoutElastic\AnimeIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\ArtistIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\EntryIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SeriesIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SongIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SynonymIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\ThemeIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\VideoIndexConfigurator"

# Update Mappings
php artisan elastic:update-mapping "App\Models\Anime"
php artisan elastic:update-mapping "App\Models\Artist"
php artisan elastic:update-mapping "App\Models\Entry"
php artisan elastic:update-mapping "App\Models\Series"
php artisan elastic:update-mapping "App\Models\Song"
php artisan elastic:update-mapping "App\Models\Synonym"
php artisan elastic:update-mapping "App\Models\Theme"
php artisan elastic:update-mapping "App\Models\Video"

# Import Models
php artisan scout:import "App\Models\Anime"
php artisan scout:import "App\Models\Artist"
php artisan scout:import "App\Models\Entry"
php artisan scout:import "App\Models\Series"
php artisan scout:import "App\Models\Song"
php artisan scout:import "App\Models\Synonym"
php artisan scout:import "App\Models\Theme"
php artisan scout:import "App\Models\Video"
```

Create user with `php artisan nova:user`.

Assign user Admin role for greatest level of access.

```
php artisan tinker
$user = User::first();
$user->role = UserRole::ADMIN;
$user->save();
```

## Running

After installation, restart your web server to apply configuration if you
haven't already.

If all went well, your AnimeThemes instance should be live at:
`http://animethemes.local` (or whatever you set the server name to)