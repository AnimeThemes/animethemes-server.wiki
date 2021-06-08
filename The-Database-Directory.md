**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

- [Factories](#factories)
- [Migrations](#migrations)
- [Schema](#schema)
- [Seeders](#seeders)

## The `database` Directory

The database directory contains factories, migrations and seeds. Please review the official documentation **[here](https://laravel.com/docs/8.x/structure#the-database-directory)**.

### Factories

Please review the official documentation **[here](https://laravel.com/docs/8.x/database-testing#defining-model-factories)**.

All models and pivots shall have a factory for development and testing purposes.

Factories are automatically discovered, so the namespace should match the model, otherwise an exception will be raised.

### Migrations

Please review the official documentation **[here](https://laravel.com/docs/8.x/migrations)**.

If making schema changes, please contact para in the Discord for verification and approval.

Note: We will not be pruning migrations for the time being as we make use of an in-memory sqlite database for testing, and we cannot make use of a schema dump for such a database.

### Schema

Please read the official documentation **[here](https://laravel.com/docs/8.x/migrations#squashing-migrations)**.

These are the schema dumps for supported RDBMS.

If we make any changes to the schema, we must update the existing schema dumps.

Note: We will not provide a sqlite schema dump for the time being. We make use of an in-memory sqlite database for testing, and the framework unfortunately does not account for this when refreshing the database between tests.

### Seeders

Please read the official documentation **[here](https://laravel.com/docs/8.x/seeding)**.

These are the classes that seed the database. They are written to be rerunnable. Most seeders are reconciling our database against external services such as the subreddit wiki or trackers like MyAnimeList.

Note: Subreddit wiki-related seeders will be pruned following the deployment of the wiki release.