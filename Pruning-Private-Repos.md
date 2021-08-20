**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This guide exists to help developers prune private repositories. By default, access to these repositories is required for a functional local instance of AnimeThemes. We must perform additional steps for our instance to be functional if we do not have access.

- [Enlightn Pro](#enlightn-pro)
  - [Composer](#composer)
- [Laravel Nova](#laravel-nova)
  - [App](#app)
  - [Config](#config)
  - [Public](#public)
  - [Resources](#resources)
  - [Tests](#tests)
  - [Composer](#composer)

## Enlightn Pro

Enlightn scans the application to provide actionable recommendations on improving its performance & security. Enlightn Pro provides additional checks and includes access to features like the Enlightn Github bot.

### Composer

In `composer.json`, remove the `enlightn/enlightnpro` entry in the `require` object.

In `composer.json`, remove the `https://satis.laravel-enlightn.com` private repository object in the `repositories` array.

## Laravel Nova

Laravel Nova is a code-driven administration panel that allows us to manage our repository.

### App

Remove the `app/Nova` directory.

Remove the `PersistentConfigServiceProvider.php` file in the `app/Providers` directory.

Remove the `NovaServiceProvider.php` file in the `app/Providers` directory.

### Config

Remove the `nova.php` file in the `config` directory.

In `config/app.php`, remove the line `App\Providers\NovaServiceProvider::class,`.

### Public

Ensure that the `public/vendor/nova` directory is removed.

### Resources

Remove the `resources/lang/vendor/nova` directory.

Remove the `resources/views/vendor/nova` directory.

### Tests

Remove the `tests/Unit/Nova` directory.

### Composer

In `composer.json`, remove the following entries in the `require` object:

* `david-griffiths/nova-dark-theme`
* `devpartners/auditable-log`
* `illuminatech/nova-config`
* `inspheric/nova-url-field`
* `laravel/nova`

In `composer.json`, remove the `joshgaber/novaunit` entry in the `require-dev` object.

In `composer.json`, remove the line `@php artisan nova:publish --ansi` in the `post-update-cmd` array in the `scripts` object.

In `composer.json`, remove the `https://nova.laravel.com` private repository object in the `repositories` array.