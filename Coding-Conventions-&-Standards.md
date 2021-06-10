**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This page exists to detail coding conventions and standards in this repository in order to assist developers in writing more consistent and cleaner code.

- [General](#general)
- [Concerns](#concerns)
- [Console](#console)
- [Contracts](#contracts)
- [Enums](#enums)
- [Events](#events)
- [Http](#http)
- [Jobs](#jobs)
- [Models](#models)
- [Notifications](#notifications)
- [Pivots](#pivots)
- [Policies](#policies)
- [Providers](#providers)
- [Repositories](#repositories)
- [Factories](#factories)
- [Seeders](#seeders)
- [Services](#services)
- [Routes](#routes)
- [Tests](#tests)

## General

animethemes-server shall follow [psr-12](https://www.php-fig.org/psr/psr-12/) extended coding style standards.

animethemes-server shall follow [psr-4](https://www.php-fig.org/psr/psr-4/) autoloading standards.

Every PHP file shall contain a [strict type declaration](https://www.php.net/manual/en/language.types.declarations.php#language.types.declarations.strict).

```php
<?php

declare(strict_types=1);

...
```

Every PHP property, function argument and return value shall contain a [type declaration](https://www.php.net/manual/en/language.types.declarations.php).

```php
protected string $name;

...

protected function formatEmbedFieldValue(mixed $value): string

...
```

### PHPDoc

Every function and property shall contain a [Docblock](https://docs.phpdoc.org/3.0/guide/guides/docblocks.html).

```php
/**
 * The array of embed fields.
 *
 * @var DiscordEmbedField[]
 */
protected array $embedFields = [];

...

/**
 * Add discord embed field.
 *
 * @param DiscordEmbedField $embedField
 * @return void
 */
protected function addEmbedField(DiscordEmbedField $embedField)
```

Every function and property shall contain a short description.

```php
/**
 * Filter set specified by the client. <-- short description
 *
 * @var QueryParser
 */
protected QueryParser $parser;

...

/**
 * Build Elasticsearch query. <-- short description
 *
 * @return SearchRequestBuilder
 */
abstract public function buildQuery(): SearchRequestBuilder;
```

Every var, param and return annotation shall declare the most explicit typehint possible, within reason. If an array shape is more complex than a depth of 1 or there exist a multitude of expected types, we can leave an ambiguous `array` typehint.

```php
/**
 * The list of fields to be included per type.
 *
 * @var array <-- ambiguous typehint for array that can be of depth greater than 1
 */
protected array $fields;

/**
 * The list of fields and direction to base sorting on.
 *
 * @var array<string, bool> <-- explicit typehint for associative array with expected types for key-value pair
 */
protected array $sorts;

/**
 * The list of filter conditions to apply to the query.
 *
 * @var Condition[] <-- explicit typehint for array of explicit type
 */
protected array $conditions;
```

Every unhandled exception shall be annotated.

```php
/**
 * Display markdown document.
 *
 * @param string $docPath
 * @return View
 * @throws HttpException
 * @throws NotFoundHttpException
 */
protected function displayMarkdownDocument(string $docPath): View
{
    $document = Jetstream::localizedMarkdownPath($docPath.'.md');

    if ($document === null) {
        abort(404); // throws HttpException or NotFoundHttpException
    }

    ...
}
```

Prefer importing to using fully qualified names.

```php
// Do this
use App\Http\Api\Filter\Anime\AnimeSeasonFilter;

...

public static function filters(): array
{
    return [
        AnimeSeasonFilter::class,
        ...
    ];
}

// Don't do this
public static function filters(): array
{
    return [
        \App\Http\Api\Filter\Anime\AnimeSeasonFilter::class,
        ...
    ];
}
```

### Namespacing

Prefer "matching" the most common canonical path of usages.

```php
// App\Contracts\Events\DiscordMessageEvent.php

// DiscordMessageEvent is used by many classes in the App\Event namespace
namespace App\Contracts\Events;
```

```php
// App\Events\Wiki\Anime\AnimeCreated.php

namespace App\Events\Anime;

...

class AnimeCreated extends AnimeEvent implements DiscordMessageEvent, UpdateRelatedIndicesEvent
```

```php
// App\Events\Billing\Balance\BalanceCreated.php

namespace App\Events\Billing\Balance;

...

class BalanceCreated extends BalanceEvent implements DiscordMessageEvent
```

Defer "matching" if there do not exist other classes requiring a different namespace.

```php
// App\Mail\InvitationMail.php

// InvitationMail is the only mailable in the application at the time of writing.
// We will leave it in the App\Mail namespace until there exists another mailable of another concern.
namespace App\Mail;
```

### Naming

Properties, variables and functions shall use camel casing.

```php
// Do this
protected int $createdFailed = 0;

// Don't do this
protected int $created_failed = 0;

```

Classes shall use pascal casing.

```php
// Do this
class SendInvitationMail implements ShouldQueue

// Don't do this
class Send_Invitation_Email implements ShouldQueue
```

Names shall be of the format `[a-zA-Z]+`.

```php
// Do this
return fn (Video $first, Video $second) => $first->basename <=> $second->basename;

// Do this
return fn (Video $firstVideo, Video $secondVideo) => $firstVideo->basename <=> $secondVideo->basename;

// Don't do this
return fn (Video $video1, Video $video2) => $video1->basename <=> $video2->basename;

// Don't do this
return fn (Video $first_video, Video $second_video) => $first_video->basename <=> $second_video->basename;
```

### Visibility

Prefer `protected` to `private` visibility for properties and functions.

```php
// Do this
protected Image $image;

// Do this
protected function getChangedAttributes(Model $model): Collection

// Don't do this
private Image $image;

// Don't do this
private function getChangedAttributes(Model $model): Collection
```

Limit number of `public` functions where possible.

```php
// We need to apply the filter in the context of a condition object
public function applyFilter(Builder $builder): Builder

// Determining if a filter matches the intended scope is internal logic and shouldn't be exposed
protected function isMatchingScope(Condition $condition): bool
```

Prefer `public` visibility for constants.

```php
// Do this
// We want to use this constant in testing contexts to mock the parser
public const PARAM_SEARCH = 'q';

// Don't do this
// We will not be able to use this constant in testing contexts and will need to redefine it or hard-code the value
public const PARAM_SEARCH = 'q';
```

## Concerns

Every trait shall be contained in the `App\Concerns` namespace.

```php
namespace App\Concerns\Services\Discord;

...

trait HasDiscordEmbedFields
```

Traits shall only be used in cases where multiple inheritance is needed.

```php
// This trait is used by two classes that are required to extend disparate abstract classes.
trait ReconcilesVideoRepositories
```

```php
class VideoReconcileCommand extends Command
{
    use ReconcilesVideoRepositories;
```

```php
class VideoSeeder extends Seeder
{
    use ReconcilesVideoRepositories;
```

## Console

Command class names shall suffix `Command`.

```php
namespace App\Console\Commands\Billing;

...

class TransactionReconcileCommand extends Command
```

Commands shall be registered explicitly in the console kernel.

```php
// App\Console\Kernel.php

/**
 * The Artisan commands provided by your application.
 *
 * @var string[]
 */
protected $commands = [
...
    TransactionReconcileCommand::class,
...
];
```

## Contracts

Every interface shall be contained in the `App\Contracts` namespace.

```php
namespace App\Contracts\Repositories;

...

interface Repository
```

## Enums

Enum class names shall prefix the model name where possible.

```php
namespace App\Enums\Models\Wiki;

...

// Used by the Anime model
final class AnimeSeason extends Enum implements LocalizedEnum
```

If the enum is used by multiple models, prefer excluding a prefix.

```php
namespace App\Enums\Models\Billing;

...

// Used by the Balance and Transaction models
final class Service extends Enum implements LocalizedEnum
```

If an enum is used by a model attribute, implement `LocalizedEnum`.

## Events

Model events shall be namespaced by the model name.

```php
namespace App\Events\Wiki\Anime;

class AnimeCreated extends AnimeEvent implements DiscordMessageEvent, UpdateRelatedIndicesEvent
```

Model event names shall be of the format `{Model|ObservableEvent}`.

```php
// Event class for the 'updated' observable event for the Anime model
class AnimeUpdated extends AnimeEvent implements DiscordMessageEvent, UpdateRelatedIndicesEvent
```

Model events shall extend an abstract class that holds model references.

```php
abstract class AnimeEvent
{
    ...

    protected Anime $anime; // The Anime instance that fired the event

    ...

    public function __construct(Anime $anime)
    {
        $this->anime = $anime;
    }

    ...

    public function getAnime(): Anime
    {
        return $this->anime;
    }
}
```

```php
// Extends the abstract class with the Anime instance that fired the event
class AnimeDeleted extends AnimeEvent implements DiscordMessageEvent
```

## Http

### Api

#### Condition

Condition class names shall suffix `Condition`.

#### Filter

Filter class names shall suffix `Filter`.

Filter classes shall be namespaced by the model name. For example, the `AnimeYearFilter` is contained in the `App\Http\Api\Filter\Wiki\Anime` namespace.

Filters shall be as explicit as possible in validating values. For example, the `AnimeYearFilter` shall only accept integer values.

### Controllers

Controller class names shall suffix `Controller`.

Controller classes shall be as slim as possible. Controllers shall only contain the logic to produce a response from the request. Please make use of middleware and form requests where possible for filtering and validation.

Controller functions shall be named after [resource actions](https://laravel.com/docs/8.x/controllers#actions-handled-by-resource-controller): index, create, store, show, edit, update, destroy.

Avoid constructors and initializing a state for controller unless otherwise necessary.

#### Api

API resource controller class names shall be of the format `{Model}Controller`. For example the `AnimeController` produces JSON responses for the Anime API resource/collection.

#### Document

Every route that responds by rendering a static markdown file shall be contained in the `App\Http\Controllers\Document` namespace.

Document controllers shall extend `DocumentController`.

#### Sitemap

Every route that responds with a sitemap shall be contained in the `App\Http\Controllers\Sitemap`.

Sitemaps shall be grouped by concern. For example, there exists a separate sitemap for community, encoding, events and guidelines.

### Middleware

The middleware handle function shall first define conditions for filtering the request, possibly breaking the chain, and otherwise falling through to handling the next closure in the chain.

Every middleware shall be registered in the web kernel.

### Requests

Request classes shall suffix `Request`.

Requests shall, in addition to validating form data, collect view data for the controller.

### Resources

JSON resource class names shall be of the format `{Model}Resource`. For example, the `AnimeResource` contains the model `Anime`.

Resource collection class names shall be of the format `{Model}Collection`. For example, the `AnimeCollection` contains the model `Anime`.

Resource classes shall be namespaced first by the Model namespace and then by `{Resource|Collection}`. For example the `AnimeCollection` class is contained in the `App\Http\Resources\Wiki\Collection` namespace.

Resources classes shall define a sensible wrap.

JSON Resource classes shall check every direct field for inclusion with a matching key in the parser's sparse fieldsets property.

JSON Resource classes shall check every relation for inclusion with a matching key in the parser's resource inclusion property.

Resource classes shall define the greatest number of sensible include paths, sortable fields and filters.

## Jobs

Job class names shall suffix `Job`.

Jobs shall explicitly define middleware and a sensible retry time limit.

## Listeners

Listeners shall be namespaced by the model name. For example, the `InitializeVideoTags` listener is contained in the `App\Listeners\Wiki\Video` namespace.

## Mail

Mail class names shall suffix `Mail`.

## Models

Models shall be namespaced by concern. For example, `Anime` is contained in the `App\Models\Wiki` namespace.

Models shall be auditable.

Models shall have factories for testing and development.

Models shall extend BaseModel where possible.

Models shall explicitly define fillable attributes.

Models shall prefer dispatchable events to observers.

Models shall explicitly define the table name and primary key.

Searchable models shall define relations to eager load when necessary.

Searchable models shall define an array that matches the index schema.

Models shall explicitly define casts for fields that are not strings, text, or timestamps.

Models shall attach pivot classes and timestamps when querying many-to-many relations.

## Notifications

Notification class names shall suffix `Notification`.

## Pivots

Every many-to-many relationship shall have a pivot class.

Pivot class names shall be of the format `{ModelOne|ModelTwo}`. For example, the `AnimeSeries` pivot is the many-to-many relationship between `Anime` and `Series`.

Pivots shall extend BasePivot where possible.

Pivots shall prefer dispatchable events to observers.

## Policies

Policy class names shall be of the format `{Model}Policy`. For example, the `AnimePolicy` class contains the model `Anime`.

Policy functions shall be explicitly defined for all possible actions on the model.

Policy functions shall only inject the needed objects. For example, if a function always returns true, do not inject a user or model into the function.

Policy functions shall prefer checking the user's current team permission.

Policy functions shall prefer querying for the existence of a pivot model to loading the models in the relation.

Permissions shall be of the format `{model:action}`. For example, the `AnimePolicy#update` function permission is `anime:update`.

## Providers

Provider class names shall suffix `Provider`.

Prefer creating new providers to polluting `AppServiceProvider`.

## Repositories

Repository class names shall suffix `Repository`.

Repository classes shall implement the Repository contract.

## Rules

Rule class names shall suffix `Rule`.

Rule classes shall define a sensible rule property and __toString function.

## Services

Services shall be instantiated through the service container where possible so that they can be mocked in testing.

## Factories

Factory classes classes shall suffix `Factory`.

Factory classes shall assign random values for each attribute.

## Seeders

Seeder classes shall suffix `Seeder`.

## Routes

Routes shall be organized into meaningful groups where possible.

No extraneous route shall be defined or reachable.

Every route shall be named.

Middleware shall be assigned during route registration.

## Tests

Test classes shall suffix `Test`.

Test classes shall be namespaced to match the app namespace of what's being tested.

Test classes shall only add the `RefreshDatabase` trait if any test function in the class creates an object.

Test classes shall only add the `WithFaker` trait if any test function in the class requires faker.

Test classes shall add the `WithoutEvents` trait if any test function in the class creates an object AND events can be suppressed.

Test class functions shall invoke the withoutEvents function if any test function in the class requires events but this function does not.

Test class function PHPDoc descriptions shall describe a functional requirement of the application.

Test class functions shall prefer using faker to hard-coding values.

Test class functions shall prefer anonymous classes to test classes for testing interfaces and abstract classes.

Test class function shall prefer mocking services to invoking them.

Test class functions shall minimize the number of objects created while preserving randomness.

Test class functions shall target one assert for one functional requirement.