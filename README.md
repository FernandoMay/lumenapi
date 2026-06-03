# Lumen API

Lumen PHP Framework REST API.

## Requirements

- PHP 8.x
- Composer

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
```

## Run

```bash
php -S localhost:8000 -t public
```

## Test

```bash
php vendor/bin/phpunit
```
