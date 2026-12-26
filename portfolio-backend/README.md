# Portfolio Backend

Laravel 11 REST API for the portfolio platform. See the [root README](../README.md) for the
architecture diagram and full deployment notes.

## Endpoints

- Public: `POST /api/login`, `GET /api/team`, `GET /api/team/{slug}`, `GET /api/projects`,
  `GET /api/projects/featured`, `GET /api/projects/{slug}`, `GET /api/services`,
  `GET /api/services/{slug}`, `POST /api/contact`
- Protected (`auth:sanctum`): logout, current user, admin resources (projects, services, team
  members, project contributions, contact requests, file uploads)

## Stack

- PHP 8.2+, Laravel 11, Sanctum cookie authentication
- SQLite for development (see `.env.example`); production settings are configured on the host

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

## Deployment

`.github/workflows/deploy.yml` at the repository root deploys this folder to EC2 with SSH, a
Docker build, container restart and `php artisan migrate --force`.
