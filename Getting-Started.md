**Note:** WIP. Please contact an admin in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This page exists to help developers perform additional setup for a running instance of AnimeThemes.

- [Users](#users)
- [Roles](#roles)

## Users

```sh
php artisan tinker
App\Models\Auth\User::factory()->create(['name' => 'User Name', 'email' => 'example@example.com', 'password' => 'password']);
```

This will create a User with the specified name and password.

## Roles

It is useful to create a user with the Admin role with permissions to all actions.

```sh
php artisan tinker
$user = App\Models\Auth\User::find(1);
$user->update(['email_verified_at' => now()]); // If you want to access Filament
$user->assignRole('Admin');
```

Note: Ensure that the permissions tables has been seeded with `php artisan db:seed --class=Database\Seeders\Auth\Permission\PermissionSeeder`