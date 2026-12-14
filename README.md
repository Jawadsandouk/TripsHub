<div align="center">

<img src="docs/images/mascot.png" alt="TripsHub mascot" width="180">

# TripsHub

### A multi-role trip booking platform for travel offices and travellers

Travel offices publish multi-stop trips. Travellers browse them, book seats and pay, then get their ticket by email. The platform owner runs everything from one dashboard: offices, users, commission and payouts.

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

</div>

---

## Overview

TripsHub is a full-stack Laravel application with three kinds of user. Each one has its own dashboard and permissions:

| Role | What they can do |
|------|------------------|
| **Owner** (platform admin) | Approve or reject office registrations and deletions. Manage users, offices, trips and bookings. Pause or cancel trips. Set global and per-office discounts. Review financials and process office withdrawals. Export data to Excel. Impersonate any user for support. |
| **Office** (travel agency) | Create multi-stop trips with images and map coordinates. Manage seats and bookings. Track revenue after commission. Request withdrawals of earnings. Export booking lists. |
| **User** (traveller) | Browse trips and offices. Book seats and pay. Get an e-ticket by email. Cancel bookings. Rate trips. Earn loyalty points. |

The interface is fully bilingual (**English / Arabic**), and the language can be switched at runtime.

## Features

**Trips**
- Multi-stop trips: every stop has its own images, coordinates and translated content
- Trip lifecycle: active, paused, cancelled, reopened
- Image uploads for trips and for each stop
- Public pages listing trips and offices

**Booking & payments**
- Seat booking checked against availability
- Checkout flow with a payment record and a masked card number (only the last 4 digits are stored)
- Booking and payment are written inside **database transactions**, so a failed payment never leaves a half-made booking
- E-ticket email sent through an event and listener (`SendBookingTicket`), and it can be resent on demand
- Global and per-office discounts applied when the price is calculated

**Loyalty & ratings**
- Each booked seat earns points. A full points-transaction history is kept, and points are reversed when a booking is cancelled
- Users can rate the trips they took

**Finance**
- A 10% platform commission is calculated on gross revenue
- Separate financial dashboards for owners and for offices
- Withdrawal workflow for offices: request, processing, then completed or rejected

**Administration**
- Office onboarding and offboarding through approval requests
- Pause or reactivate accounts. A paused user is blocked by middleware
- Excel exports (trips, bookings, offices, users, requests) built with OpenSpout
- Owners can impersonate a user, with a safe way back to their own account

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | Laravel 12, PHP 8.2+ |
| Auth | Laravel Breeze, with role-based middleware |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Database | MySQL 8 (SQLite also works for local dev) |
| Exports | OpenSpout (XLSX) |
| Mail | Laravel Mail with events and listeners |
| i18n | Laravel localization (`lang/en.json`, `lang/ar.json`) |
| DevOps | Docker Compose (PHP-FPM, Nginx, MySQL, phpMyAdmin) |
| Testing | PHPUnit feature tests |

## Data model

```
User ──┬── Trip (office) ──┬── TripStop ── TripStopImage
       │                   ├── TripImage
       │                   ├── Booking ── Payment
       │                   └── Rating
       ├── Booking
       ├── PointTransaction
       ├── WithdrawalRequest
       ├── OfficeRegistrationRequest
       └── OfficeDeletionRequest
```

## Getting started

### Option 1: Docker (recommended)

```bash
git clone https://github.com/Jawadsandouk/TripsHub.git
cd TripsHub
cp .env.example .env        # set DB_HOST=mysql, DB_PASSWORD=root
docker-compose up -d --build
```

| Service | URL |
|---------|-----|
| App | http://localhost:8000 |
| phpMyAdmin | http://localhost:8080 |

On the first run, the MySQL container imports the demo database. For more commands and troubleshooting, see [DOCKER_SETUP.md](DOCKER_SETUP.md).

### Option 2: Local

Requirements: PHP 8.2+, Composer, Node.js 18+, and MySQL or SQLite.

```bash
git clone https://github.com/Jawadsandouk/TripsHub.git
cd TripsHub
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve
```

## Running tests

```bash
php artisan test
```

## Project structure

```
app/
├── Http/Controllers/   # Trip, Booking, Payment, Financial, Withdrawal, Export, Admin…
├── Http/Middleware/    # role checks, paused-user guard, locale
├── Models/             # Trip, TripStop, Booking, Payment, Rating, PointTransaction…
├── Events/ Listeners/  # booking ticket email
lang/                   # en / ar translations
resources/views/        # Blade views per role: owner/, office/, user/, trips/, bookings/
database/migrations/    # full schema history
docker/                 # Nginx config + container entrypoint
```

## Authors

Built by **Jawad Sandouk**.
