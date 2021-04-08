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

## Framework Properties

These properties are provided by the framework.

### APP_NAME

This value is the name of your application. This value is used when the framework needs to place the application's name in a notification or any other location as required by the application or its packages.

We specify `AnimeThemes` by default, but this can be changed to whatever we like.

### APP_ENV

This value determines the "environment" your application is currently running in. This may determine how you prefer to configure various services the application utilizes

This should be specified as `local`. Some tooling will behave differently if the environment is specified as `staging` or `production`. For example, we assume that we have a redis process in non-local environments. Some authorization gates will be bypassed in local environments for ease of access to nova and telescope.

### APP_DEBUG

When your application is in debug mode, detailed error messages with stack traces will be shown on every error that occurs within your application. If disabled, a simple generic error page is shown.

It is recommended to set this value to `true` for local environments so that we can more closely inspect exceptions.

### APP_URL

This URL is used by the console to properly generate URLs when using the Artisan command line tool. You should set this to the root of your application so that it is used when running Artisan tasks.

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

### APP_VIDEO_URL

### MAL_BEARER_TOKEN

### TRANSPARENCY_BEARER_TOKEN

### ALLOW_DISCORD_NOTIFICATIONS