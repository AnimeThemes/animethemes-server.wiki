**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

Here we will configure the basic attributes of the application for our development environment.

- [Framework Properties](#framework-properties)
  - [APP_NAME](#app_name)
  - [APP_ENV](#app_env)
  - [APP_DEBUG](#app_debug)
  - [APP_URL](#app_url)
  - [ASSET_URL](#asset_url)
  - [APP_KEY](#app_key)
- [Custom Properties](#custom-properties)
  - [ALLOW_VIDEO_STREAMS](#allow_video_streams)
  - [MAL_BEARER_TOKEN](#mal_bearer_token)
  - [TRANSPARENCY_BEARER_TOKEN](#transparency_bearer_token)
  - [ALLOW_DISCORD_NOTIFICATIONS](#allow_discord_notifications)

## Framework Properties

These properties are provided by the framework.

### APP_NAME

This value is the name of the application. This value is used when the framework needs to place the application's name in a notification or any other location as required by the application or its packages.

We specify `AnimeThemes` by default, but this can be changed to whatever we like.

### APP_ENV

This value determines the "environment" the application is currently running in. This may determine how to configure various services the application utilizes.

This should be specified as `local`. Some tooling will behave differently if the environment is specified as `staging` or `production`. For example, we assume that we have a redis process in non-local environments. Some authorization gates will be bypassed in local environments for ease of access to nova and telescope.

### APP_DEBUG

When the application is in debug mode, detailed error messages with stack traces will be shown on every error that occurs within the application. If disabled, a simple generic error page is shown.

It is recommended to set this value to `true` for local environments so that we can more closely inspect exceptions.

### APP_URL

This URL is used by the console to properly generate URLs when using the Artisan command line tool. This should be set as the root of the application so that it is used when running Artisan tasks.

If we have configured a servername in our web server, we should use that value here.

Example: `http://animethemes.local`

### ASSET_URL

This setting can be useful if we host assets on an external service like Amazon S3 or another CDN.

For local environments, we can leave this `null` as we are compiling and publishing assets within our project.

### APP_KEY

This key is used by the Illuminate encrypter service and should be set to a random, 32 character string, otherwise these encrypted strings will not be safe.

Run `php artisan key:generate` to set this value.

## Custom Properties

These properties are feature flags that are specific to AnimeThemes.

### ALLOW_VIDEO_STREAMS

When video streams are allowed, requests to the video.show route will stream video. If disabled, requests to the video.show route will redirect the user to the welcome page.

If we do not have an access token to the video repository or own testing bucket, it is recommended to leave this value `false`. If set to `true`, we need to ensure that we have configured the needed properties for the `videos` disk in the `config/filesystems.php` file.

### MAL_BEARER_TOKEN

Bearer HTTP authentication scheme token used for MAL API calls. This is used solely for seeding purposes, and the seeder will be pruned from the project on the deployment of the wiki release, so we can leave this `null`.

If, for some reason, we need to use this seeder, [this](https://gitlab.com/-/snippets/2039434) script can be used to generate an access token.

### TRANSPARENCY_BEARER_TOKEN

Bearer HTTP authentication scheme token used for hosting API calls. This is needed for the transparency page, but can be left `null` unless work is being done specifically for this page.

### ALLOW_DISCORD_NOTIFICATIONS

When discord notifications are allowed, event listeners shall send discord notifications to the configured discord channel through the configured bot. If discord notifications are not allowed, event listeners shall not send discord notifications.

We may leave this as `false` if we do not want to dispatch discord notifications. If set to `true`, we need to ensure that we have configured the needed properties for the `discord` service in the `config/services.php` file AND the needed properties for our desired [queue worker](https://laravel.com/docs/8.x/queues#running-the-queue-worker) in `config/queue.php` to process the dispatched jobs to the configured service.