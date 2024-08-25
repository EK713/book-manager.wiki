# Installation of Laravel Passport
To get started with OAuth 2.0 in Laravel using Passport, follow these steps:

### 1. Install Passport via Composer
Run the following command in your terminal to install Laravel Passport:

```bash
composer require laravel/passport
```

### 2. Run Migrations
After installing Passport, you need to run the migrations to create the necessary tables for storing OAuth data:

```bash
php artisan migrate
```

### 3. Install Passport
After running migrations, install Passport:

```bash
php artisan passport:install
```

[Next: Run Migrations](Run Migrations)