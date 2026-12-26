# Portfolio Platform

Portfolio platform with a public website and an integrated admin studio. The repository contains
a React frontend and a Laravel REST API backend.

## Architecture

<p align="center"><img src="docs/diagrams/portfolio_architecture.png" alt="Portfolio architecture" width="650"></p>

## Repository layout

| Path | Purpose |
|---|---|
| `portfolio-frontend/` | React 19, TypeScript, Vite, TailwindCSS, shadcn/ui, TanStack Query, Zustand |
| `portfolio-backend/` | Laravel 11 REST API with Sanctum cookie authentication and SQLite database |
| `.github/workflows/deploy.yml` | Deploys the backend to EC2 on pushes to `main` that touch `portfolio-backend/**` |

## Backend API

Public endpoints: `POST /api/login`, `GET /api/team`, `GET /api/team/{slug}`, `GET /api/projects`,
`GET /api/projects/featured`, `GET /api/projects/{slug}`, `GET /api/services`,
`GET /api/services/{slug}`, `POST /api/contact` (rate limited). Protected endpoints under
`auth:sanctum` cover admin login state, projects, services, team members, contributions, contact
requests and file uploads.

## Frontend

The SPA reads data from `/api/*`, which Vercel rewrites to the backend. It also rewrites all other
paths to `index.html` for client-side routing.

## Deployment

- Frontend: Vercel project using `portfolio-frontend/vercel.json`.
- Backend: GitHub Actions workflow connects over SSH to the EC2 host, pulls `main`, rebuilds the
  `portfolio_api` Docker image, starts the container on port 80 and runs `php artisan migrate`.
- Required GitHub secrets: `HOST`, `USERNAME`, `KEY` (SSH private key). Never commit them.

## Local setup (backend)

```bash
cd portfolio-backend
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

## Local setup (frontend)

```bash
cd portfolio-frontend
npm ci
npm run dev
```

## Notes

- `portfolio-frontend/dist` is checked in; rebuild after frontend changes.
- This repository is a fork of `figo05-ai/Portfolio`; credit for the original work belongs to its
  authors.
