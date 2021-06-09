**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This page exists to detail coding conventions and standards in this repository in order to assist developers in writing more consistent and cleaner code.

- [General](#general)

## General

animethemes-server shall follow [psr-12](https://www.php-fig.org/psr/psr-12/) extended coding style standards.

animethemes-server shall follow [psr-4](https://www.php-fig.org/psr/psr-4/) autoloading standards.

Every PHP file shall contain a [strict type declaration](https://www.php.net/manual/en/language.types.declarations.php).

Every PHP property, function argument and return value shall contain a type declaration.

### PHPDoc

Every function and property shall contain a PHPDoc block.

Every function and property shall contain a short description.

Every var, param and return annotation shall declare the most explicit typehint possible, within reason. If an array shape is more complex than a depth of 1 or there exist a multitude of expected types, we can leave an ambiguous `array` typehint.

Every unhandled exception shall be annotated.

Prefer importing to using fully qualified names.

### Namespacing

Prefer "matching" the most common canonical path of usages. For example, `App\Contracts\Events\DiscordMessageEvent.php` is implemented by `App\Events\Anime\AnimeCreated.php` and `App\Events\Billing\Balance\BalanceCreated.php`, among many other classes in the `App\Events` namespace.

Defer "matching" if there do not exist other classes requiring a different namespace. For example, `App\Mail\InvitationEmail.php` is the only Mailable in the application, so we will leave it in the `App\Mail` namespace until there exists another Mailable with a different canonical usage.

### Naming

Properties, variables and functions shall use camel casing.

Classes shall use pascal casing.

Names shall be of the format `[a-zA-Z]+`.

### Visibility

Prefer `protected` to `private` visibility for properties and functions.

Limit number of `public` functions where possible.