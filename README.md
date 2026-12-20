# USA-Garages Website

A garage and automotive services website with a Laravel REST API backend and a Next.js frontend.

## Repository layout

```
backend/          Laravel application (to be scaffolded with Composer)
frontend/         Next.js application (planned)
documentation/    Architecture, database and API contracts
```

## Technology

- Backend: Laravel (PHP 8.3+ recommended), REST API
- Authentication: Laravel Sanctum
- Authorization: Spatie Laravel Permission
- Database: MySQL 8+
- Frontend: Next.js + TypeScript (separate application)
- API prefix: `/api/v1`

## Backend setup

The repository contains the backend architecture and implementation specification. Generate the official Laravel framework skeleton locally before installing application modules:

```bash
composer create-project laravel/laravel backend
cd backend
composer require laravel/sanctum
composer require spatie/laravel-permission
cp .env.example .env
php artisan key:generate
```

Configure MySQL credentials in `.env`, then publish package configuration and run migrations as directed by the installed package versions:

```bash
php artisan vendor:publish --provider="Spatie\\Permission\\PermissionServiceProvider"
php artisan migrate
```

Do not commit `.env`, credentials, tokens, or production secrets.

## Planned modules

1. Authentication and admin access
2. Dashboard and reporting
3. Garage profiles and categories
4. Automotive services and garage-service relationships
5. Customers and appointment bookings
6. Contact enquiries
7. Media and asset management
8. CMS pages, testimonials and SEO metadata
9. Website settings and contact details

## API conventions

- Version all endpoints under `/api/v1`.
- Use JSON request and response bodies.
- Validate input with Form Request classes.
- Serialize output with API Resource classes.
- Apply policies/permissions to admin operations.
- Paginate collection endpoints.
- Use database transactions for multi-step writes.
- Store uploaded media on a configured Laravel filesystem disk.
- Keep public website endpoints separate from authenticated admin endpoints.

## Project status

This initial commit establishes the project documentation and backend contract. Application code, migrations, automated tests and frontend implementation are subsequent work items.