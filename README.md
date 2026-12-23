# COT Buea Server

The backend API for the College of Technology (COT), University of Buea's student registration and course-management platform. It handles student authentication, course registration, CA/exam mark uploads, mobile-money fee payments, and the admin-facing data behind the department's digital workflow.

This is one of three repos in the COT Buea suite, all under [ndenyambi](https://github.com/ndenyambi):

- **COT-Buea-Server** (this repo) — the Laravel API
- [COT-Buea-Client](https://github.com/ndenyambi/COT-Buea-Client) — the student-facing frontend
- [COT-Buea-Admin](https://github.com/ndenyambi/COT-Buea-Admin) — the staff/admin frontend

## What it does

Students register, enroll in courses, pay departmental fees via MTN/Orange Mobile Money, and lecturers upload CA and exam marks — all through this API. Key responsibilities:

- Student registration and login (Laravel Sanctum token auth)
- Course registration per department/faculty
- CA and exam mark upload by lecturers
- Fee payment via [MeSomb](https://mesomb.hachther.com) (MTN/Orange Mobile Money in XAF/XOF)
- SMS and email notifications (course updates, password resets)
- Admin dashboard data (department stats, faculty lists, student records)
- Transcript/PDF generation

## Tech stack

- **Framework:** Laravel (PHP)
- **Auth:** Laravel Sanctum (token-based API auth)
- **Database:** MySQL (via Eloquent ORM)
- **Payments:** MeSomb (mobile money gateway for Cameroon)
- **SMS:** Nexmo/Vonage
- **PDF generation:** for transcripts/reports
- **Frontend consumers:** two separate React/JS clients (student + admin), not bundled here

## Architecture

```mermaid
graph TD
    Student[Student Client] -->|HTTPS / Sanctum token| API[COT Buea Server - Laravel API]
    Admin[Admin Client] -->|HTTPS / Sanctum token| API
    API --> DB[(MySQL)]
    API --> MeSomb[MeSomb Mobile Money API]
    API --> SMS[Nexmo SMS]
    API --> Mail[Mail - Gmail/SMTP]
    API --> Storage[Local/Cloud File Storage - profile photos, uploads]
```

Core data model: `User` (students/staff), `Admin`, `Department`, `Course`, `Transaction` (payments), `PersonalAccessToken` (Sanctum). Routes split between public (`/register`, `/login`, `/forgot-password`), and `auth:sanctum`-protected (course registration, profile, password management, payments).

## Local setup

```bash
git clone https://github.com/ndenyambi/COT-Buea-Server.git
cd COT-Buea-Server
composer install
cp .env.example .env
php artisan key:generate
```

Configure your `.env` (see Environment Variables below), then:

```bash
php artisan migrate --seed
php artisan serve
```

The API will be available at `http://localhost:8000`. Point either client repo's API base URL at this address.

## Environment variables

Set these in `.env` — never commit real values:

| Variable | Purpose |
|---|---|
| `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection |
| `APP_KEY` | Laravel encryption key (`php artisan key:generate`) |
| `MeSomb_APP_KEY`, `MeSomb_API_KEY`, `MeSomb_PIN` | MeSomb mobile-money credentials — from your [MeSomb application dashboard](https://mesomb.hachther.com/en/applications) |
| `NEXMO_KEY`, `NEXMO_SECRET` | SMS sending via Nexmo/Vonage |
| `MAIL_MAILER`, `MAIL_HOST`, `MAIL_USERNAME`, `MAIL_PASSWORD` | Email notifications |

## Deployment

This is a stateful PHP app with a MySQL dependency, so it isn't a candidate for a static/free-tier frontend host. A practical free-tier path:

1. **Database:** provision a free MySQL instance (e.g. Railway's free Postgres/MySQL tier, or Aiven's free tier for MySQL).
2. **App hosting:** deploy the Laravel app to [Railway](https://railway.app) or [Render](https://render.com) using a PHP buildpack or a Docker image (`php:8-fpm` + nginx, or Laravel Sail as a base).
3. Set all environment variables above in the host's dashboard, run `php artisan migrate --seed` via a one-off deploy command.
4. Point both client apps' API base URL env var at the deployed server's URL.
5. Configure CORS (`config/cors.php`) to allow the deployed client origins.

## Credit

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com).
