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
- [Listeners](#listeners)
- [Mail](#mail)
- [Models](#models)
- [Notifications](#notifications)
- [Pivots](#pivots)
- [Policies](#policies)
- [Providers](#providers)
- [Repositories](#repositories)
- [Rules](#rules)
- [Services](#services)
- [Factories](#factories)
- [Seeders](#seeders)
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
private const PARAM_SEARCH = 'q';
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

```php
namespace App\Enums\Models\Wiki;

...

final class ThemeType extends Enum implements LocalizedEnum
```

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

```php
namespace App\Http\Api\Condition;

...

class WhereCondition extends Condition
```

#### Filter

Filter class names shall suffix `Filter`.

```php
namespace App\Http\Api\Filter\Wiki\Video;

...

class VideoNcFilter extends BooleanFilter
```

Filter classes shall be namespaced by the model name.

```php
namespace App\Http\Api\Filter\Wiki\Anime;

...

class AnimeYearFilter extends Filter
```

Filters shall be as explicit as possible in validating values.

```php
// App\Http\Api\Filter\EnumFilter.php

// An enum filter shall only accept filter values that match a key in the enum class (case-insensitive)
protected function getValidFilterValues(array $filterValues): array
{
    return array_values(
        array_filter(
            $filterValues,
            function (string $filterValue) {
                return $this->enumClass::hasKey(Str::upper($filterValue));
            }
        )
    );
}
```

### Controllers

Controller class names shall suffix `Controller`.

```php
namespace App\Http\Controllers;

...

class WelcomeController extends Controller
```

Controller classes shall be as slim as possible. Controllers shall only contain the logic to produce a response from the request. Please make use of middleware and form requests where possible for filtering and validation.

```php
namespace App\Http\Controllers\Wiki;

...

class VideoController extends StreamableController
{
    ...

    public function show(Video $video): StreamedResponse
    {
        // Produce the streamed response from the video
        // There are two middleware that perform additional filtering
        // 1. Check if video streaming is enabled for this environment
        // 2. Record the view count
        return $this->streamContent($video);
    }
}
```

Controller functions shall be named after [resource actions](https://laravel.com/docs/8.x/controllers#actions-handled-by-resource-controller): index, create, store, show, edit, update, destroy.

```php
// Do this
public function show()

// Don't do this
public function do()

// Don't do this
public function encoding()
```

Avoid constructors and initializing a state for the controller unless otherwise necessary.

```php
namespace App\Http\Controllers\Sitemap;

...

class SitemapController extends Controller
{

    ...

    // The class only contains the function to handle the action
    public function show(): Response
    {
        return response()
            ->view('sitemap.index')
            ->header('Content-Type', 'text/xml');
    }
}
```

#### Api

API resource controller class names shall be of the format `{Model}Controller`.

```php
namespace App\Http\Controllers\Api\Wiki;

...

// API controller for the Anime model
class AnimeController extends BaseController
```

#### Document

Every route that responds by rendering a static markdown file shall be contained in the `App\Http\Controllers\Document` namespace.

```php
namespace App\Http\Controllers\Document;

...

class CommunityController extends DocumentController
```

Document controllers shall extend `DocumentController`.

```php
namespace App\Http\Controllers\Document;

...

class EventController extends DocumentController
```

#### Sitemap

Every route that responds with a sitemap shall be contained in the `App\Http\Controllers\Sitemap` namespace.

```php
namespace App\Http\Controllers\Sitemap;

...

class GuidelinesSitemapController extends Controller
```

### Middleware

The middleware handle function shall first define conditions for filtering the request, possibly breaking the chain, and otherwise falling through to handling the next closure in the chain.

```php
namespace App\Http\Middleware;

...

class IsVideoStreamingAllowed
{
    ...

    // If video streaming is not allowed, redirect the user.
    // Otherwise, continue to the next middleware in the chain
    public function handle(Request $request, Closure $next): mixed
    {
        if (! Config::get('app.allow_video_streams', false)) {
            return redirect(route('welcome'));
        }

        return $next($request);
    }
}
```

Every middleware shall be registered in the web kernel.

```php
// App\Http\Kernel.php

protected $routeMiddleware = [
    ...
    'is_video_streaming_allowed' => IsVideoStreamingAllowed::class,
    ...
];
```

### Requests

Request classes shall suffix `Request`.

```php
namespace App\Http\Requests;

...

class TransparencyRequest extends FormRequest
```

Requests shall, in addition to validating form data, collect view data for the controller.

```php
namespace App\Http\Controllers;

...

class TransparencyController extends Controller
{
   ...

    // The form request object passes data to the view
    public function show(TransparencyRequest $request): View
    {
        return view('transparency', [
            'balances' => $request->getBalances(),
            'transactions' => $request->getTransactions(),
            'filterOptions' => $request->getValidDates(),
            'selectedDate' => $request->getSelectedDate(),
        ]);
    }
}
```

### Resources

JSON resource class names shall be of the format `{Model}Resource`.

```php
namespace App\Http\Resources\Wiki\Resource;

...

// JSON API resource class for the Artist model
class ArtistResource extends BaseResource
```

Resource collection class names shall be of the format `{Model}Collection`.

```php
namespace App\Http\Resources\Billing\Collection;

...

// JSON API collection class for the Balance model
class BalanceCollection extends BaseCollection
```

Resource classes shall be namespaced first by the Model namespace and then by `{Resource|Collection}`.

```php
// The model is contained in the Wiki namespace and the class is a JSON API collection class
namespace App\Http\Resources\Wiki\Collection;

...

class AnimeCollection extends BaseCollection
```

Resources classes shall define a sensible wrap.

```php
namespace App\Http\Resources\Wiki\Resource;

...

class EntryResource extends BaseResource
{
    ...

    // A sensible wrap
    // We need this property for scoping
    public static $wrap = 'entry';

    ...
}
```

JSON Resource classes shall check every direct field for inclusion with a matching key in the parser's sparse fieldsets property.

```php
namespace App\Http\Resources\Wiki\Resource;

...

class EntryResource extends BaseResource
{
    ...

    public function toArray($request): array
    {
        return [
            ...
            'id' => $this->when($this->isAllowedField('id'), $this->entry_id), // check if field is allowed
            ...
        ];
    }

    ...
}
```

JSON Resource classes shall check every relation for inclusion with a matching key in the parser's resource inclusion property.

```php
namespace App\Http\Resources\Wiki\Resource;

...

class EntryResource extends BaseResource
{
    ...

    public function toArray($request): array
    {
        return [
            ...
            'theme' => ThemeResource::make($this->whenLoaded('theme'), $this->parser), // check if relation is loaded
            ...
        ];
    }

    ...
}
```

Resource classes shall define the greatest number of sensible include paths, sortable fields and filters.

```php
namespace App\Http\Resources\Wiki\Collection;

...

class EntryCollection extends BaseCollection
{
    ...

    // A sensible list of allowed include paths to make endpoint meaningful
    public static function allowedIncludePaths(): array
    {
        return [
            'theme',
            'theme.anime',
            'videos',
        ];
    }

    // A sensible list of allowed sort fields to make the endpoint meaningful
    public static function allowedSortFields(): array
    {
        return [
            'entry_id',
            'created_at',
            'updated_at',
            'deleted_at',
            'version',
            'nsfw',
            'spoiler',
            'theme_id',
        ];
    }

    // A sensible list of filters to make the endpoint meaningful
    public static function filters(): array
    {
        return [
            EntryNsfwFilter::class,
            EntrySpoilerFilter::class,
            EntryVersionFilter::class,
            CreatedAtFilter::class,
            UpdatedAtFilter::class,
            DeletedAtFilter::class,
            TrashedFilter::class,
        ];
    }
}
```

## Jobs

Job class names shall suffix `Job`.

```php
namespace App\Jobs;

...

class SendDiscordNotificationJob implements ShouldQueue
```

Jobs shall explicitly define middleware and a sensible retry time limit.

```php
namespace App\Jobs;

...

class SendDiscordNotificationJob implements ShouldQueue
{
    // define middleware
    public function middleware(): array
    {
        return [new RateLimited()];
    }

    // define sensible retry limit
    public function retryUntil(): DateTime
    {
        return now()->addMinutes(15);
    }
}
```

## Listeners

Listeners shall be namespaced by the model name.

```php
namespace App\Listeners\Video;

...

class InitializeVideoTags
```

## Mail

Mail class names shall suffix `Mail`.

```php
namespace App\Mail;

class InvitationMail extends Mailable
```

## Models

Models shall be namespaced by concern.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
```

Models shall be auditable.

```php
namespace App\Models;

...

abstract class BaseModel extends Model implements Auditable, Nameable
{
    ...

    use \OwenIt\Auditing\Auditable;

    ...
}
```

Models shall have factories for testing and development.

```php
namespace App\Models;

...

abstract class BaseModel extends Model implements Auditable, Nameable
{
    ...

    use HasFactory;

    ...
}
```

Models shall extend BaseModel where possible.

```php
namespace App\Models\Wiki;

...

class Artist extends BaseModel
```

Models shall explicitly define fillable attributes.

```php
namespace App\Models\Wiki;

...

class Image extends BaseModel
{
    ...

    protected $fillable = ['path', 'facet', 'size', 'mimetype'];

    ...
}
```

Models shall prefer dispatchable events to observers.

```php
namespace App\Models\Wiki;

...

class ExternalResource extends BaseModel
{
    ...

    protected $dispatchesEvents = [
        'created' => ExternalResourceCreated::class,
        'deleted' => ExternalResourceDeleted::class,
        'restored' => ExternalResourceRestored::class,
        'updated' => ExternalResourceUpdated::class,
    ];

    ...
}
```

Models shall explicitly define the table name and primary key.

```php
namespace App\Models\Billing;

...

class Transaction extends BaseModel
{
    ...

    protected $table = 'transaction';

    protected $primaryKey = 'transaction_id';

    ...
}
```

Searchable models shall define relations to eager load when necessary.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
{
    ...

    protected function makeAllSearchableUsing(Builder $query): Builder
    {
        return $query->with('synonyms');
    }

    ...
}
```

Searchable models shall define an array that matches the index schema.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
{
    ...

    public function toSearchableArray(): array
    {
        $array = $this->toArray();
        $array['synonyms'] = $this->synonyms->toArray();

        return $array;
    }

    ...
}
```

Models shall explicitly define casts for fields that are not strings, text, or timestamps.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
{
    ...

    protected $casts = [
        'season' => 'int',
        'year' => 'int',
    ];

    ...
}
```

Models shall attach pivot classes and timestamps when querying many-to-many relations.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
{
    ...

    public function series(): BelongsToMany
    {
        return $this->belongsToMany('App\Models\Series', 'anime_series', 'anime_id', 'series_id')
            ->using(AnimeSeries::class)
            ->withTimestamps();
    }

    ...
}
```

## Notifications

Notification class names shall suffix `Notification`.

```php
namespace App\Notifications;

...

class DiscordNotification extends Notification implements ShouldQueue
```

## Pivots

Every many-to-many relationship shall have a pivot class.

```php
namespace App\Models\Wiki;

...

class Anime extends BaseModel
{
    ...

    public function series(): BelongsToMany
    {
        return $this->belongsToMany('App\Models\Series', 'anime_series', 'anime_id', 'series_id')
            ->using(AnimeSeries::class)
            ->withTimestamps();
    }

    ...
}
```

Pivot class names shall be of the format `{ModelOne|ModelTwo}`.

```php
namespace App\Pivots;

...

// This class is the many-to-many relationship between Anime and Series
class AnimeSeries extends BasePivot
```

Pivots shall extend BasePivot where possible.

```php
namespace App\Pivots;

...

class ArtistSong extends BasePivot
```

Pivots shall prefer dispatchable events to observers.

```php
namespace App\Pivots;

...

class VideoEntry extends BasePivot
{
    ...

    protected $dispatchesEvents = [
        'created' => VideoEntryCreated::class,
        'deleted' => VideoEntryDeleted::class,
    ];

    ...
}
```

## Policies

Policy class names shall be of the format `{Model}Policy`.

```php
namespace App\Policies\Wiki;

...

// The policy class for the Anime model
class AnimePolicy
```

Policy functions shall be explicitly defined for all possible actions on the model.

```php
namespace App\Policies\Wiki;

...

class AnimePolicy
{
    public function viewAny(): bool {}

    public function view(): bool {}

    public function create(User $user): bool {}

    public function update(User $user): bool {}

    public function delete(User $user): bool {}

    public function restore(User $user): bool {}

    public function forceDelete(User $user): bool {}

    public function attachAnySeries(User $user): bool {}

    public function attachSeries(User $user, Anime $anime, Series $series): bool {}

    public function detachSeries(User $user): bool {}

    public function attachAnyExternalResource(User $user): bool {}

    public function attachExternalResource(User $user): bool {}

    public function detachExternalResource(User $user): bool {}

    public function attachAnyImage(User $user): bool {}

    public function attachImage(User $user, Anime $anime, Image $image): bool {}

    public function detachImage(User $user): bool {}
}
```

Policy functions shall only inject the needed objects.

```php
namespace App\Policies\Wiki;

...

// The policy class for the Anime model
class AnimePolicy
{
    ...

    // Neither a User or Anime object is needed
    public function view(): bool
    {
        return true;
    }

    ...

    // A User object is needed but not an Anime object
    public function update(User $user): bool
    {
        return $user->hasCurrentTeamPermission('anime:update');
    }

    // All injectible objects are needed
    public function attachSeries(User $user, Anime $anime, Series $series): bool
    {
        if (AnimeSeries::where($anime->getKeyName(), $anime->getKey())->where($series->getKeyName(), $series->getKey())->exists()) {
            return false;
        }

        return $user->hasCurrentTeamPermission('anime:update');
    }
}
```

Policy functions shall prefer checking the user's current team permission.

```php
// Do this
return $user->hasCurrentTeamPermission('anime:update');

// Don't do this
return $user->hasTeamPermission($team, 'anime:update');
```

Policy functions shall prefer querying for the existence of a pivot model to loading the models in the relation.

```php
// Do this
if (AnimeImage::where($anime->getKeyName(), $anime->getKey())->where($image->getKeyName(), $image->getKey())->exists()) {
    return false;
}

// Don't do this
if ($anime->images->contains($image)) {
    return false;
}
```

Permissions shall be of the format `{model:action}`.

```php
namespace App\Policies\Wiki;

...

// The policy class for the Anime model
class AnimePolicy
{
    ...

    // The permission to update an Anime is anime:update
    public function update(User $user): bool
    {
        return $user->hasCurrentTeamPermission('anime:update');
    }

    ...
}
```

## Providers

Provider class names shall suffix `Provider`.

```php
namespace App\Providers;

...

class PersistentConfigServiceProvider extends AbstractPersistentConfigServiceProvider
```

Prefer creating new providers to polluting `AppServiceProvider`.

```php
// Do this
class LazyLoadingProvider extends ServiceProvider
{
    ...

    public function boot()
    {
        Model::preventLazyLoading();

        Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
            $class = get_class($model);

            Log::info("Attempted to lazy load [{$relation}] on model [{$class}]");
        });
    }

    ...
}

// Don't do this
class AppServiceProvider extends ServiceProvider
{
    ...

    public function boot()
    {
        Model::preventLazyLoading();

        Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
            $class = get_class($model);

            Log::info("Attempted to lazy load [{$relation}] on model [{$class}]");
        });
    }
}

```

## Repositories

Repository class names shall suffix `Repository`.

```php
namespace App\Repositories\Service;

...

class VideoRepository implements Repository
```

Repository classes shall implement the Repository contract.

```php
namespace App\Repositories\Eloquent;

...

abstract class EloquentRepository implements Repository
```

## Rules

Rule class names shall suffix `Rule`.

```php
namespace App\Rules\Billing;

...

class TransparencyDateRule implements Rule
```

Rule classes shall define a sensible rule property and __toString function.

```php
namespace App\Rules\Wiki;

...

class ResourceSiteDomainRule implements Rule
{
    ...

    protected string $rule = 'resource_site';

    ...

    public function __toString()
    {
        return "{$this->rule}:{$this->site}";
    }
}
```

## Services

Services shall be instantiated through the service container where possible so that they can be mocked in testing.

```php
// Do this
App::make(DigitalOceanBalanceRepository::class)

// Don't do this
new DigitalOceanBalanceRepository()
```

## Factories

Factory classes classes shall suffix `Factory`.

```php
namespace Database\Factories\Wiki;

...

class AnimeFactory extends Factory
```

Factory classes shall assign random values for each attribute.

```php
namespace Database\Factories\Wiki;

...

class AnimeFactory extends Factory
{
    ...

    public function definition(): array
    {
        return [
            'slug' => Str::slug($this->faker->words(3, true), '_'),
            'name' => $this->faker->words(3, true),
            'year' => intval($this->faker->year()),
            'season' => AnimeSeason::getRandomValue(),
            'synopsis' => $this->faker->text,
        ];
    }

    ...
}
```

## Seeders

Seeder classes shall suffix `Seeder`.

```php
namespace Database\Seeders;

...

class SeriesSeeder extends Seeder
```

## Routes

Routes shall be organized into meaningful groups where possible.

```php
// Search Routes
Route::get('search', [SearchController::class, 'index'])->name('search.index');

// Billing Resources
Route::apiResource('balance', BalanceController::class)->only(['index', 'show']);
Route::apiResource('transaction', TransactionController::class)->only(['index', 'show']);

// Wiki Routes
Route::apiResource('anime', AnimeController::class)->only(['index', 'show']);
...
```

No extraneous route shall be defined or reachable.

```php
// Only register the show action. We don't need any other action for this object.
Route::resource('image', ImageController::class)->only('show')->middleware('without_trashed:image');
```

Every route shall be named.

```php
// Explicitly name the route if not inferred as is done with resource registration
Route::get('/', [WelcomeController::class, 'show'])->name('welcome');
```

Prefer assigning middleware during route registration.

```php
// Do this
Route::resource('video', VideoController::class)->only('show')->middleware(['is_video_streaming_allowed', 'without_trashed:video']);
```

```php

namespace App\Http\Controllers;

...

class VideoController extends Controller
{
    ...

    public function __construct()
    {
        // Do this
        $this->middleware(['is_video_streaming_allowed', 'without_trashed:video'])->only('show');

        // Don't do this
        $this->middleware(['is_video_streaming_allowed', 'without_trashed:video']);
    }
```

## Tests

Test classes shall suffix `Test`.

```php
namespace Events;

...

class UpdateRelatedIndicesTest extends TestCase
```

Test classes shall be namespaced to match the app namespace of what's being tested.

```php
namespace Jobs;

...

class SendDiscordNotificationTest extends TestCase
```

Test classes shall only add the `RefreshDatabase` trait if any test function in the class creates an object.

```php
namespace Events;

...

class AnimeTest extends TestCase
{
    use RefreshDatabase;

    ...

    public function testAnimeCreatedEventDispatched()
    {
        Event::fake();

        Anime::factory()->create(); // creates an object

        Event::assertDispatched(AnimeCreated::class);
    }

    ...
}
```

Test classes shall only add the `WithFaker` trait if any test function in the class requires faker.

```php
namespace Console;

...

class VideoReconcileTest extends TestCase
{
    use WithFaker;

    ...

    public function testDirectoryNoResults()
    {
        $fs = Storage::fake('videos');

        $fs->makeDirectory($this->faker->word()); // requires faker

        $this->artisan(VideoReconcileCommand::class)->expectsOutput('No Videos created or deleted or updated');
    }

    ...
}
```

Test classes shall add the `WithoutEvents` trait if any test function in the class creates an object AND events can be suppressed.

```php
namespace Http\Api\Image;

...

class ImageIndexTest extends TestCase
{
    // We can suppress events for all tests
    use WithoutEvents;

    ...
}
```

Test class functions shall invoke the withoutEvents function if any test function in the class requires events but this function does not.

```php
namespace Http\Api\Anime;

...

class AnimeIndexTest extends TestCase
{
    ...

    public function testPaginated()
    {
        $this->withoutEvents(); // this test can suppress events

        ...
    }

    ...

    public function testAllowedIncludePaths()
    {
        // $this->withoutEvents(); is not called. We need events to fire for this test function.
        $allowedPaths = collect(AnimeCollection::allowedIncludePaths());
        $includedPaths = $allowedPaths->random($this->faker->numberBetween(0, count($allowedPaths)));
    }

    ...
}
```

Test class function PHPDoc descriptions shall describe a functional requirement of the application.

```php
namespace Rules;

...

class ResourceSiteDomainRuleTest extends TestCase
{
    ...

    /**
     * The Resource Site Domain Rule shall return true if the link matches the site.
     *
     * @return void
     */
    public function testResourceSiteDomainRulePasses() {}

    ...
}
```

Test class functions shall prefer using faker to hard-coding values.

```php
// Do this
$type = $this->faker->word();

// Don't do this
$type = 'test';
```

Test class functions shall prefer anonymous classes to test classes for testing interfaces and abstract classes.

```php
// Do this
$event = new class implements DiscordMessageEvent
{
    ...
};

$job = new SendDiscordNotification($event);

// Don't do this
$event = new TestDiscordMessageEvent();

$job = new SendDiscordNotification($event);
```

Test class function shall prefer mocking services to invoking them.

```php
// Do this
public function testNoResults()
{
    $mock = $this->mock(DigitalOceanBalanceRepository::class);

    $mock->shouldReceive('all')
        ->once()
        ->andReturn(Collection::make());

    // bind the mocked instance into the container so that the mock is returned when we ask for this class to be initialized
    $this->app->instance(DigitalOceanBalanceRepository::class, $mock);

    $this->artisan(BalanceReconcileCommand::class, ['service' => Service::DIGITALOCEAN()->key])->expectsOutput('No Balances created or deleted or updated');
}

// Don't do this
public function testNoResults()
{
    // The service will be invoked because we do not have a binding for the service repository
    $this->artisan(BalanceReconcileCommand::class, ['service' => Service::DIGITALOCEAN()->key])->expectsOutput('No Balances created or deleted or updated');
}
```

Test class functions shall target one assert for one functional requirement.

```php
/**
 * A Discord Notification shall deliver a Discord Message.
 *
 * @return void
 */
public function testToDiscordMessage()
{
    $message = DiscordMessage::create();

    $notification = new DiscordNotification($message);

    // One assertion for one functional requirement
    static::assertInstanceOf(DiscordMessage::class, $notification->toDiscord(new AnonymousNotifiable()));
}
```