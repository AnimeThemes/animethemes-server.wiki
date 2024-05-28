**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This page exists to help developers perform additional setup for a running instance of AnimeThemes.

- [Users](#users)
- [Roles](#roles)

## Users

There are a few methods of creating Users in the application.

**User Factory**

```sh
php artisan tinker
User::factory()->create();
```

This will create a User with a random name from Faker and a password of 'password'.

**Filament User Command**

```sh
php artisan filament:user
Name:
> 
Email Address:
>
Password:
>
```

This will create a User with the specified name and password.

## Roles

It is useful to create a user with the Admin role with permissions to all actions.

```sh
php artisan tinker
$user = User::find(1);
$user->update(['email_verified_at' => now()]); // If you want to access Filament
$user->assignRole('Admin');
```

Note: Ensure that the permissions tables has been seeded with `php artisan db:seed --class=Database\Seeders\Auth\Permission\PermissionSeeder`