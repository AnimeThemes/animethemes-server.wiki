**Note:** WIP. Please contact para in the [Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing information.

---

## Introduction

This guide exists to help developers set up a local instance of AnimeThemes.

## Development Environment

A webserver such as [XAMPP](https://www.apachefriends.org/download.html) is needed to serve the application.

## Composer

Laravel utilizes [Composer](https://getcomposer.org/download/) to manage its dependencies.

Note: There is one dependency that requires a license key for installation. Contact para in the [Discord](https://discordapp.com/invite/m9zbVyQ) for the `auth.json` that will be needed in your project root directory.

## npm

Laravel Mix provides a fluent API for defining Webpack build steps for Laravel applications using several common CSS and JavaScript pre-processors. Before triggering Mix, you must first ensure that [Node.js and NPM](https://nodejs.org/en/download/) are installed.

## Elasticsearch

Laravel Scout provides a simple, driver based solution for adding full-text search to Eloquent models. AnimeThemes uses an [Elasticsearch](https://www.elastic.co/downloads/elasticsearch?latest) driver.

## Setup

Clone the repository. In XAMPP, this would be targeted in the `%XAMPP Installation Directory%/htdocs` directory.

Optional: To customize your VirtualHost, replace the blocks in `%XAMPP Installation Directory%/apache/conf/extra/httpd-vhosts.conf`.

```
<VirtualHost *:80>
    DocumentRoot "%XAMPP Installation Directory%/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "%XAMPP Installation Directory%/htdocs/animethemes-server/public"
    ServerName animethemes.local
</VirtualHost>
```

Create the database for your development environment.

In XAMPP, start MySQL. Visit `localhost/phpmyadmin` and create database `animethemes`.

Copy the contents of the `.env.example` file to a new file `.env`. In your `.env` file, configure the following for your local database access.

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=animethemes
DB_USERNAME=root
DB_PASSWORD=
```

Also in your `.env` file, configure the following for object storage if you have access.

```
AWS_ACCESS_KEY_ID=<Your Access Key Here>
AWS_SECRET_ACCESS_KEY=<Your Secret Key Here>
AWS_DEFAULT_REGION=<Region>
AWS_ENDPOINT=<Endpoint>
AWS_BUCKET=<Bucket>
```

Also in your `.env` file, specify the environment as local.

`APP_ENV=local`

Also in your `.env` file, specify your VirtualHost if you have customized it.

`APP_URL=http://animethemes.local`

Also in your `.env` file, specify the Elasticsearch scout driver for searching.

```
SCOUT_QUEUE=true
SCOUT_DRIVER=elastic
```
Recommended: Set the log channel to rotate daily.

`LOG_CHANNEL=daily`

Recommended: Set the mailer to log so that emails are printed to the logs.

`MAIL_MAILER=log`

Recommended: Disable video streaming. Video cannot be requested without access tokens.

`ALLOW_VIDEO_STREAMS=false`

Create directory `public/img/grill` and add a grill collection if desired.

Install vendor dependencies with `composer install` in the project root directory.

Install node_module dependencies with `npm install` in the project root directory.

Execute `npm run dev` in the project root directory to build assets.

Migrate the database with `php artisan migrate`.

Import database from wiki dump, which can be found [here](https://github.com/AnimeThemes/animethemes-db-dump/).

Run `%Elasticsearch Installation Directory%/bin/elasticsearch.bat` to launch elasticsearch node.

Create search indices

```
php artisan elastic:create-index "App\ScoutElastic\AnimeIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\ArtistIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\EntryIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SeriesIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SongIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\SynonymIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\ThemeIndexConfigurator"
php artisan elastic:create-index "App\ScoutElastic\VideoIndexConfigurator"
```

Update Mappings

```
php artisan elastic:update-mapping "App\Models\Anime"
php artisan elastic:update-mapping "App\Models\Artist"
php artisan elastic:update-mapping "App\Models\Entry"
php artisan elastic:update-mapping "App\Models\Series"
php artisan elastic:update-mapping "App\Models\Song"
php artisan elastic:update-mapping "App\Models\Synonym"
php artisan elastic:update-mapping "App\Models\Theme"
php artisan elastic:update-mapping "App\Models\Video"
```

Import Models

```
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