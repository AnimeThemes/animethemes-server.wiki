**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

- [Factories](#factories)
- [Migrations](#migrations)
- [Schema](#schema)
- [Seeders](#seeders)

## The [`database`](https://laravel.com/docs/8.x/structure#the-database-directory) Directory

The database directory contains factories, migrations and seeds.

### [Factories](https://laravel.com/docs/8.x/database-testing#defining-model-factories)

This directory contains the Eloquent model factories that allow us to create one or many models with random test data.

### [Migrations](https://laravel.com/docs/8.x/migrations)

This directory contains the migrations that define the database schema.

Please contact para if making a schema change for verification and approval.

### [Schema](https://laravel.com/docs/8.x/migrations#squashing-migrations)

This directory contains the schema dumps for supported RDBMS.

If we make any changes to the schema, we must update the existing schema dumps.

Note: We will not provide a sqlite schema dump for the time being. We make use of an in-memory sqlite database for testing, and the framework unfortunately does not account for this when refreshing the database between tests.

### [Seeders](https://laravel.com/docs/8.x/seeding)

This directory contains the classes that seed the database. They are written to be rerunnable. Most seeders are reconciling our database against external services such as the subreddit wiki or trackers like MyAnimeList.

Note: Subreddit wiki-related seeders will be pruned following the deployment of the wiki release.