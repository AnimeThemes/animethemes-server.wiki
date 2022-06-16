**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This guide exists to help developers set up a local instance of AnimeThemes.

- [Prerequisites](#prerequisites)
- [Setup](#setup)
  - [Web Server](#web-server)
  - [Database](#database)
  - [PHP](#php)
- [Configuration](#configuration)
  - [Required](#required)
  - [Optional](#optional)
- [Installation](#installation)
- [Running](#running)

## Prerequisites

* A webserver such as [Apache](https://httpd.apache.org/download.cgi) or
[Nginx](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/)
* PHP 8.1
* An RDBMS such as MySQL, PostgreSQL or SQLite
* [composer](https://getcomposer.org/download/) for vendor dependencies
* [Node.js and NPM](https://nodejs.org/en/download/) for compiling and publishing assets

A LAMP stack, such as [XAMPP](https://www.apachefriends.org/download.html), can
also be used to set up Apache, MySQL, and PHP.

## Setup

Clone the repository in the webserver's `htdocs/` or `www/` directory.
```bash
git clone https://github.com/AnimeThemes/animethemes-server.git
cd animethemes-server
```

Copy the contents of the `.env.example` file to a new file `.env`.

### Web Server

Next, we will configure our web server [here](/AnimeThemes/animethemes-server/wiki/Server-Setup) to serve the application.

### Database

Next, we will create the database for our development environment. Follow the configuration guide [here](/AnimeThemes/animethemes-server/wiki/Database-Setup) to define the database connection.

### PHP

We should ensure that we have the following extensions enabled for php. This can be verified in the `php.ini` file in our installation.

`fileinfo` - Needed to detect MIME type of files during seeding.

`gd` - Needed to fake image files for testing.

`intl` - Needed for formatting currency fields in Nova.

## Configuration

The `.env` file will be provided with sensible default values from the example file. Features that require external services are disabled by default.

Development needs will vary depending on the work being done. The full list of configuration options can be found [here](/AnimeThemes/animethemes-server/wiki/Configuration) for review.

### Required

Here we will review the necessary configuration options for a running instance of AnimeThemes.

Specify the server name for the webserver in the `APP_URL` property. Example: `http://animethemes.local`.

Run `php artisan key:generate` to set a value for `APP_KEY`.

### Optional

Here we will review the configuration options for enabling additional features.

If we want to enable video streams, we need to set the `ALLOW_VIDEO_STREAMS` property to `true`. We also need S3 access from the moderation team or we need to provide our own s3 storage solution. Instructions on S3 storage setup can be found [here](/AnimeThemes/animethemes-server/wiki/S3).

If we want to enable discord notifications, we need to set the `ALLOW_DISCORD_NOTIFICATIONS` property to true. We will need to configure a [Queue](/AnimeThemes/animethemes-server/wiki/Configuration#queue) to process the dispatched events through a worker. Finally, we will need to create a [Discord application](https://discord.com/developers/applications) and register it `config/services.php`.

If we want to enable scout, we need to configure [Elasticsearch](/AnimeThemes/animethemes-server/wiki/Elasticsearch).

## Installation

* By default, AnimeThemes requires access to private repositories for a functional local instance. If we do not have access provided to use, we must first perform additional steps detailed [here](/AnimeThemes/animethemes-server/wiki/Pruning-Private-Repos) for our instance to be functional.

* Install vendor dependencies with `composer install` in the project root
directory.

* Install node_module dependencies with `npm install` in the project root
directory.

* Execute `npm run development` in the project root directory to build and publish assets.

* Migrate the database with `php artisan migrate`.

* Import database from the `animethemes-db-dump.sql` wiki dump for the targeted release. Database dumps are hosted
  [here](https://github.com/AnimeThemes/animethemes-db-dump/).

* If we have configured Elasticsearch, ensure an instance is running and execute the index migrations with `php artisan elastic:migrate`.

* If we have configured Elasticsearch, import models into our indices using:

```sh
# Import Models
php artisan scout:import "App\Models\Wiki\Anime"
php artisan scout:import "App\Models\Wiki\Anime\AnimeSynonym"
php artisan scout:import "App\Models\Wiki\Anime\AnimeTheme"
php artisan scout:import "App\Models\Wiki\Anime\Theme\AnimeThemeEntry"
php artisan scout:import "App\Models\Wiki\Artist"
php artisan scout:import "App\Models\Wiki\Series"
php artisan scout:import "App\Models\Wiki\Song"
php artisan scout:import "App\Models\Wiki\Studio"
php artisan scout:import "App\Models\Wiki\Video"
```

## Running

After installation, restart the web server to apply the configuration.

If all went well, AnimeThemes should be live at `http://animethemes.local` (or whatever set the server name is set to).