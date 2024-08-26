# 1. Installation of Laravel Passport
To get started with OAuth 2.0 in Laravel using Passport, follow these steps:

### 1.1. Install Passport via Composer
Run the following command in your terminal to install Laravel Passport:

```bash
composer require laravel/passport
```

### 1.2. Run Migrations
After installing Passport, you need to run the migrations to create the necessary tables for storing OAuth data:

```bash
php artisan migrate
```

### 1.3. Install Passport
After running migrations, install Passport:

```bash
php artisan passport:install
```

### 1.4. Configure the AuthServiceProvider
Open the AuthServiceProvider located at app/Providers/AuthServiceProvider.php and add the passport::routes(); method to the boot method:

```bash
use Laravel\Passport\Passport;

public function boot()
{
  $this->registerPolicies();
  Passport::routes();
}
```

### 1.5. Update the User Model
Add the HasApiTokens trait to the User Model located at app/Models/User.php:

```bash
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable
{
  use HasApiTokens, Notifiable;
}
```

### 1.6. Configure the API Guard
In the config/auth.php, configure the API guard to use Passport as the driver:

```
  'api'=> [
    'driver'=>'passport',
    'provider'=>'users',
],
```

[Next: Grant Types](GrantTypes)