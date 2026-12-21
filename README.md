# Real Estate Management System

A Laravel web application for browsing and managing real estate listings. It provides public property discovery alongside dedicated workflows for customers, agents, and administrators.

## Features

- Browse and search property listings, locations, and agent profiles.
- View property details and contact agents about a listing.
- Customer accounts with profiles, wishlists, and agent messaging.
- Agent dashboards for managing listings, photo and video galleries, messages, orders, and subscription payments.
- Admin tools for managing properties, agents, customers, packages, locations, property types, amenities, orders, and site content.
- Public blog, FAQs, testimonials, contact form, and email subscriptions.
- PayPal and Stripe payment integrations for agent subscriptions.

## Technology

- PHP 8.2+ and Laravel 12
- SQLite by default (configurable for other Laravel-supported databases)
- Vite, Tailwind CSS 4, and Node.js/npm
- PayPal and Stripe PHP SDKs

## Getting started

### Requirements

Install PHP 8.2 or newer, Composer, and Node.js with npm. Make sure the PHP extensions required by Laravel and the selected database driver are enabled.

### Install

```bash
git clone https://github.com/Himel-032/Realstate-Management-System.git
cd Realstate-Management-System
composer install
npm install
cp .env.example .env
```

The example environment uses SQLite. Create the database file if it does not exist, then generate the application key and run the migrations and seeders:

```bash
touch database/database.sqlite
php artisan key:generate
php artisan migrate --seed
```

To use another database, update the `DB_*` settings in `.env` before running migrations. The database seeder creates an initial administrator account; review `database/seeders/AdminSeeder.php` and change the seeded credentials before using the application outside local development.

### Run locally

Start the Laravel server, queue worker, log viewer, and Vite development server together:

```bash
composer run dev
```

Alternatively, run `php artisan serve` and `npm run dev` in separate terminals. Build frontend assets for deployment with:

```bash
npm run build
```

Configure mail and payment provider credentials in your environment before using email verification or PayPal/Stripe checkout. Do not commit real credentials to the repository.

## Tests

Run the Laravel test suite with:

```bash
composer test
```

## Project structure

- `app/Http/Controllers` - public, customer, agent, and admin request handling
- `app/Models` - application data models
- `database/migrations` - database schema
- `database/seeders` - initial application data
- `resources/views` - Blade templates for the public site and dashboards
- `routes/web.php` - web routes

## License

See the repository for licensing information.
