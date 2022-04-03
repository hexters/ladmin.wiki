# 🚀 Quickstart

The magic of creating an Administrator page.

![Dashboard](https://github.com/hexters/assets/blob/main/ladmin/v2/captures/dashboard.png?raw=true)

Follow the steps below to get started faster! Add the repository by running the command below.

```bash
$ composer require hexters/ladmin
```

Use `\Hexters\Ladmin\LadminAccount` into model `\App\Modules\User` see the example.
```php
. . .
use Hexters\Ladmin\LadminAccount;

class User extends Authenticatable {

  use HasApiTokens, HasFactory, Notifiable, LadminAccount;

  . . .
```

Open file `\Database\Seeders\DatabaseSeeder`, add the code below or you can create your own seeder file.
```php

\App\Models\User::factory(10)->create();

```

Install ladmin component and assets.
```bash
$ php artisan ladmin:install
```

Run migrate and seed, to install ladmin database tables
```bash
$ php artisan migrate --seed
```

And run seeder ladmin module, to assign role and permission to existing user.
```bash
$ php artisan module:seed Ladmin
```

Installation is complete, please access `http://localhost:8000/administrator`

![Login Page](https://github.com/hexters/assets/blob/main/ladmin/v2/captures/login-page.png?raw=true)
