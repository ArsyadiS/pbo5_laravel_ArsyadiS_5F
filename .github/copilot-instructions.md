<!-- .github/copilot-instructions.md -->
# Copilot / AI Agent Instructions — Inventaris (Laravel)

Purpose: quick, actionable guidance for an AI coding agent to be productive in this repository.

- **Big picture**: This is a Laravel 10 (PHP 8.1+) monolith using standard MVC. HTTP routes live in `routes/` and are wired by `app/Providers/RouteServiceProvider.php` into two middleware groups: `web` (views/sessions) and `api` (prefixed with `api`, rate-limited). Frontend assets are built with Vite (`resources/js`, `resources/css`, `vite.config.js`). Key files: `artisan`, `composer.json`, `package.json`, `phpunit.xml`.

- **Project boundaries & data flow**:
  - Request entry: `public/index.php` -> Laravel kernel (`app/Http/Kernel.php`).
  - Routes: `routes/web.php` (blade views) and `routes/api.php` (JSON, Sanctum-protected endpoints).
  - Controllers: `app/Http/Controllers/*` (only `Controller.php` exists now). Add new controllers here using namespace `App\\Http\\Controllers`.
  - Models: `app/Models/*` (Eloquent). `app/Models` is PSR-4 autoloaded as `App\\Models` (see `composer.json`).
  - DB schema: `database/migrations/*` and seeds/factories in `database/`.

- **Common developer workflows & exact commands** (Windows / Laragon-friendly):
  - Install PHP deps: `composer install` (post-create script copies `.env` from `.env.example`).
  - Install JS deps & dev server: `npm install` then `npm run dev` (vite hot reload).
  - Build assets for production: `npm run build`.
  - Start app (dev): `php artisan serve` or use Laragon's virtual host — either is acceptable.
  - Create app key: `php artisan key:generate` (composer post-create usually runs this).
  - Run DB migrations: `php artisan migrate` (set `.env` DB config first).
  - Run tests: `./vendor/bin/phpunit` (on Windows prefer `vendor\\bin\\phpunit.bat`).
  - Format/lint: `./vendor/bin/pint` (Pint is installed in `require-dev`).

- **Project-specific conventions & patterns** (examples found in repo):
  - Routes are grouped by middleware in `app/Providers/RouteServiceProvider.php`. When adding API endpoints, prefer `routes/api.php` so rate-limiting and `api` prefix apply automatically.
  - Controller base: extend `App\\Http\\Controllers\\Controller` (file: `app/Http/Controllers/Controller.php`).
  - Autoloading: PSR-4 maps `App\\` -> `app/` (update `composer.json` only when changing this layout).
  - Tests: `tests/Unit` and `tests/Feature` are enabled via `phpunit.xml`. `phpunit.xml` sets `APP_ENV=testing`, `QUEUE_CONNECTION=sync`, and other test-friendly envs. If tests need DB, uncomment or set `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:` for faster runs.
  - Asset pipeline: Vite + `laravel-vite-plugin` (see `package.json`). Use `resources/js/bootstrap.js` and `resources/js/app.js` for entry points.

- **Integration points & external deps**:
  - Auth/API: `laravel/sanctum` is installed — API endpoints often use `auth:sanctum` middleware (see `routes/api.php`).
  - HTTP client: `guzzlehttp/guzzle` available for server-side HTTP calls.
  - JS toolchain: `vite`, `axios`, and `laravel-vite-plugin`.

- **When making changes an AI agent should do (practical checklist)**:
  - Update or add routes in `routes/*.php`. Prefer `api.php` for JSON endpoints.
  - Create controllers under `app/Http/Controllers` and models under `app/Models`. Use proper namespaces.
  - After adding PHP classes, run `composer dump-autoload` if new classes are not found.
  - Run `php artisan migrate` only when a dev DB is available and `.env` is configured.
  - Run unit/feature tests with `vendor/bin/phpunit` after changes. For quick iteration, enable in-memory sqlite in `phpunit.xml` or in CI environment.
  - If editing frontend files, run `npm run dev` to validate Vite builds and HMR.

- **Files to check for context before editing**:
  - `routes/web.php`, `routes/api.php` — routing and middleware groups
  - `app/Providers/RouteServiceProvider.php` — route loading & rate limiting
  - `app/Http/Controllers/Controller.php` — controller base class
  - `app/Models/` — domain models
  - `database/migrations/` — db schema history
  - `resources/js/`, `resources/css/`, `vite.config.js` — frontend build
  - `composer.json`, `package.json`, `phpunit.xml` — scripts and test settings

If this file replaced an older `.github/copilot-instructions.md`, tell me which parts you'd like preserved or expanded (for example: CI details, contributor rules, or branch naming). Any missing workflows you rely on (special local host setup with Laragon, Docker compose, or third-party services) — add those and I'll integrate them.

-- End of instructions
