**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

- [Actions](#actions)
- [Concerns](#concerns)
- [Console](#console)
- [Contracts](#contracts)
- [Enums](#enums)
- [Events](#events)
- [Exceptions](#exceptions)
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
- [View](#view)

## The `app` Directory

This is the core of the application. Most classes will be contained here.

### [Actions](https://jetstream.laravel.com/2.x/concept-overview.html#actions)

This directory contains actions that correspond to a Jetstream or Fortify feature such as creating a team or deleting a user. These are stubs provided by Jetstream.

### Concerns

This directory contains the traits of the project. The name `Concerns` has been adopted to match the convention of Laravel. For example, we have a [`ReconcilesVideoRepositories`](/AnimeThemes/animethemes-server/blob/wiki/app/Concerns/Reconcile/Wiki/ReconcilesVideoRepositories.php) trait for our video seeder and reconcile:video console command.

### [Console](https://laravel.com/docs/8.x/structure#the-console-directory)

The console directory contains custom Artisan commands for the application. For example, we have a [`db:dump`](/AnimeThemes/animethemes-server/blob/wiki/app/Console/Commands/Wiki/DatabaseDumpCommand.php) command that can produce a database dump of our wiki-related tables intended for developers to seed their local database with.

### [Contracts](https://laravel.com/docs/8.x/contracts)

This directory contains the interfaces of the project. The name `Contracts` has been adopted to match the convention of Laravel. For example, we have some events implement a [`DiscordMessageEvent`](/AnimeThemes/animethemes-server/blob/wiki/app/Contracts/Events/DiscordMessageEvent.php) contract to mark events that can send discord messages.

### Enums

This directory contains the enums of the project. For example, we have an [`AnimeSeason`](/AnimeThemes/animethemes-server/blob/wiki/app/Enums/Models/Wiki/AnimeSeason.php) enum to represent the Winter, Spring, Summer and Fall anime seasons. These classes are powered by the [`BenSampo/laravel-enum`](https://github.com/BenSampo/laravel-enum) dependency.

Note: At the time of writing, php does not natively support enums.

### [Events](https://laravel.com/docs/8.x/structure#the-events-directory)

This directory contains the events of the project. For example, we have an [`AnimeCreated`](/AnimeThemes/animethemes-server/blob/wiki/app/Events/Wiki/Anime/AnimeCreated.php) event registered to the `created` hook of an `Anime` model.

### [Exceptions](https://laravel.com/docs/8.x/structure#the-exceptions-directory)

This directory contains the application's exception handler and custom exceptions thrown by the application. At the time of writing, we have not implemented any custom exceptions.

### [Http](https://laravel.com/docs/8.x/structure#the-http-directory)

This directory contains classes that handle requests and produce responses.

#### Api

This directory contains classes related to the JSON:API implementing classes.

The `Filter` directory contains JSON:API filters. For example, the [`AnimeYearFilter`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Api/Filter/Wiki/Anime/AnimeYearFilter.php) allows us to filter on the `year` field of the `Anime` resource.

The `Criteria` directory contains classes related to building API Query Criteria. For example, the [`TrashedCriteria`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Api/Criteria/Filter/TrashedCriteria.php) provides filter criteria to filter on the trashed status of a model.

#### [Controllers](https://laravel.com/docs/8.x/controllers)

This directory contains controllers classes.

The `Api` directory contains controllers that handle JSON:API requests. For example, the [`AnimeController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Api/Wiki/AnimeController.php) class handles requests to the `/api/anime` and `/api/anime/{slug}` endpoints, which both return JSON responses of anime resources.

The `Auth` directory contains controllers that handle Authentication requests. For example, the [`RegisterController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Auth/RegisterController.php) handles registration of new users.

The `Document` directory contains controllers that handle requests to static pages rendered from markdown files. For example, the [`FaqController`](https://github.com/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Document/FaqController.php) displays the FAQ page which is rendered from the [`faq.md`](/AnimeThemes/animethemes-server/blob/wiki/resources/markdown/faq.md) file.

The `Sitemap` directory contains controllers that handle requests to sitemaps. For example, the [`EncodingSitemapController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Sitemap/EncodingSitemapController.php) handles requests to the encoding sitemap, which lists the pages available for the Encoding Index.

[`ImageController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Wiki/ImageController.php) and [`VideoController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Wiki/VideoController.php) handles requests to stream images and videos from object storage, respectively.

[`TransparencyController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/Billing/TransparencyController.php) handles requests to the Transparency Page.

[`WelcomeController`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Controllers/WelcomeController.php) handles requests to the Welcome Page.

#### [Middleware](https://laravel.com/docs/8.x/middleware)

This directory contains the middleware that filter HTTP requests entering the application. For example, we have a [`IsVideoStreamingAllowed`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Middleware/IsVideoStreamingAllowed.php) middleware that redirects the user if the `app.allow_video_streams` configuration setting is false and otherwise lets the request be handled by the next middleware in the chain.

#### [Requests](https://laravel.com/docs/8.x/validation#form-request-validation)

This directory contains the form request classes used for request validation. For example, we have a [`TransparencyRequest`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Requests/TransparencyRequest.php) that performs the validation and captures the view data for the Transparency Page.

#### [Resources](https://laravel.com/docs/8.x/eloquent-resources)

This directory contains the API resources that transform eloquent models to JSON responses. For example, the [`AnimeResource`](/AnimeThemes/animethemes-server/blob/wiki/app/Http/Resources/Wiki/Resource/AnimeResource.php) transforms an Anime model to a JSON response-friendly array.

### [Jobs](https://laravel.com/docs/8.x/queues#creating-jobs)

This directory contains the classes of queueable jobs for the application. For example, the [`SendDiscordNotificationJob`](/AnimeThemes/animethemes-server/blob/wiki/app/Jobs/SendDiscordNotificationJob.php) queues a discord notification.

### [Listeners](https://laravel.com/docs/8.x/events#defining-listeners)

This directory contains the classes that handle events. For example, the [`SendInvitationMail`](/AnimeThemes/animethemes-server/blob/wiki/app/Listeners/Auth/Invitation/SendInvitationMail.php) listener handles an InvitationCreated event by sending an invitation email.

### [Mail](https://laravel.com/docs/8.x/mail#generating-mailables)

This directory contains the classes that represent the emails that can be sent by the application. For example, the [`InvitationMail`](/AnimeThemes/animethemes-server/blob/wiki/app/Mail/InvitationMail.php) mail builds an invitation email from the [`invitation.blade.php`](/AnimeThemes/animethemes-server/blob/wiki/resources/views/mail/invitation.blade.php) view.

### [Models](https://laravel.com/docs/8.x/eloquent)

This directory contains the classes that represent Eloquent models. Here we are defining the primary relational objects of the application and registering behaviors to packages like scout and auditing. For example, the [`Anime`](/AnimeThemes/animethemes-server/blob/wiki/app/Models/Wiki/Anime.php) model represents an Anime object and its events, attributes, relations, etc.

### [Notifications](https://laravel.com/docs/8.x/notifications)

This directory contains the classes that send notifications to various delivery channels. For example, [DiscordNotification](/AnimeThemes/animethemes-server/blob/wiki/app/Notifications/DiscordNotification.php) class sends discord notifications for database updates.

### [Pivots](https://laravel.com/docs/8.x/eloquent-relationships#defining-custom-intermediate-table-models)

This directory contains the models for pivots that represent many-to-many relationships between two models. For example, the [`AnimeSeries`](/AnimeThemes/animethemes-server/blob/wiki/app/Pivots/AnimeSeries.php) pivot represents the many-to-many relation between the `Anime` and `Series` models.

### [Policies](https://laravel.com/docs/8.x/authorization#creating-policies)

This directory contains the classes that organize authorization logic for a particular model or resource. For example, the [`AnimePolicy`](/AnimeThemes/animethemes-server/blob/wiki/app/Policies/Wiki/AnimePolicy.php) policy defines the users that can perform actions on the `Anime` model.

### [Providers](https://laravel.com/docs/8.x/providers)

This directory contains the service providers that bootstrap the application. For example, the [`AuthServiceProvider`](/AnimeThemes/animethemes-server/blob/wiki/app/Providers/AuthServiceProvider.php) provider bootstraps the policies, default password broker and nova gate.

### Repositories

This directory contains the classes that represent repositories of models. For example, the [`VideoRepository`](/AnimeThemes/animethemes-server/blob/wiki/app/Repositories/Service/DigitalOcean/VideoRepository.php) repository represents the collection of `Video` models transformed from the `videos` filesystem disk. These repositories are used in reconciliation processes, where we are performing set reconciliation between a source and destination repository.

### [Rules](https://laravel.com/docs/8.x/validation#custom-validation-rules)

This directory contains the classes that perform custom validation. For example, the [`ResourceSiteDomainRule`](/AnimeThemes/animethemes-server/blob/wiki/app/Rules/Wiki/ResourceSiteDomainRule.php) rule validates that a link matches the expected domain of the site.

### Services

This directory contains classes that pertain to external services or single actions.

For example, the [`DiscordEmbedField`](/AnimeThemes/animethemes-server/blob/wiki/app/Services/Discord/DiscordEmbedField.php) class pertains to formatting a [Discord embed field](https://discord.com/developers/docs/resources/channel#embed-object-embed-field-structure).

For example, the [`DiscoverRelationCollection`](/AnimeThemes/animethemes-server/blob/wiki/app/Services/Http/Resources/DiscoverRelationCollection.php) class matches a ResourceCollection class to a query builder model.

### [View](https://jetstream.laravel.com/2.x/concept-overview.html#layouts)

This directory contains layouts that render Livewire components. These are stubs provided by Jetstream.