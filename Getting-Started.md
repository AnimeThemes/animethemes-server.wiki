**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

This page exists to help developers perform additional setup for a running instance of AnimeThemes.

- [Project Structure](#project-structure)
- [Routes](#routes)
- [Users](#users)
- [Teams](#teams)

## Project Structure

This is a listing of directories with an explanation of their contents to help developers navigate the project. These directories are detailed **[here](/AnimeThemes/animethemes-server/wiki/Project-Structure)**.

## Routes

Route|Description|Authenticated
-|-|-
`/`|Welcome page|No
`/admin`|Administration Panel (Nova)|Yes
`/api`|Base URL for API endpoints|No
`/api/docs`|API Documentation|No
`/community`|Community Index|No
`/dashboard`|Dashboard|Yes
`/donate`|Donations|No
`/encoding`|Encoding Index|No
`/event`|Event Index|No
`/faq`|Frequently Asked Questions|No
`/guidelines`|Guidelines Index|No
`/horizon`|Horizon|Yes
`/image`|Stream Image|No
`/login`|Login|No
`/privacy-policy`|Privacy Policy|No
`/profile`|Profile Management|Yes
`/register`|Registration|Needs Token
`/sitemap`|Sitemap Index|No
`/team`|Team Management|Yes
`/terms-of-service`|Terms of Service|No
`/telescope`|Telescope|Yes
`/transparency`|Billing Transparency|No
`/video`|Stream Video|No

## Users

There are a few methods of creating Users in the application.

**User Factory**

```sh
php artisan tinker
User::factory()->create();
```

This will create a User with a random name from Faker and a password of 'password'.

**Nova User Command**

```sh
php artisan nova:user
Name:
> 
Email Address:
>
Password:
>
```

This will create a User with the specified name and password.

**Invitations**

Acting as a User with Admin access to Nova, create a new Invitation. This will send an invitation email to our configured mail driver.

Find the registration link in the invitation email and follow the link in a new browser. We will be taken to the Registration Screen.

Fill in our desired password and submit. This will trigger an email verification email.

Find the verification link in the invitation email and follow the link in the same browser. We will be authenticated as the new user.

## Teams

To create a team, we must first create a User and set this user's `id` attribute as the `TEAM_CREATOR_ID` property.

**Option 1: By Console**

```sh
php artisan tinker
$user = User::find(Config::get('jetstream.creator'));
$action = new CreateTeam;
$team = $action->create($user, ['name' => 'Team Name']);
```

**Option 2: In-system**

Authenticate as the the user. In the Team Selection menu, select Create New Team.

Submit the form. The team should be created.