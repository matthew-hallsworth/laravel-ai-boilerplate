# Laravel AI Architecture & Execution Rules

## General Development Guidelines
- Always use DDEV for a Laravel project and use the latest version of Laravel available
- Provide and update a proper set of instructions in README.md for using DDEV in the local environment
- Ensure that DDEV is running prior to executing any testing
- The `post-create-project-cmd` composer hook (key:generate, sqlite touch, migrate) only fires on `composer create-project` and will NOT re-run on a fresh clone of this repo. Document the `.env` setup, `key:generate`, and `migrate` steps explicitly in README.md rather than assuming that hook covers them.
- All test commands should be available via a set of composer shortcuts:
```
"phpstan": [
    "./vendor/bin/phpstan analyse --memory-limit 1G"
],
"test": [
    "@php artisan test"
],
"pint": [
    "@php vendor/bin/pint --test"
],
"pint-fix": [
    "@php vendor/bin/pint"
],
```

## 🛠️ Build and Test Commands
- **Install environment:** ddev composer install && ddev npm install
- **Run migrations:** ddev artisan migrate
- **Run test suite:** ddev composer test
- **Run static analysis:** ddev composer phpstan
- **Fix code style:** ddev composer pint-fix

## 💻 Code Style Guidelines
- **Standard:** Follow PSR-12 and Laravel Pint defaults.
- **Architecture:** Keep controllers thin. Move business logic to dedicated `App\Actions` or `App\Services`.
- **Laravel First** Always use best practice Laravel approaches where possible, research community alternatives where not possible.
- **Type Safety:** Prefer explicit return types on all controller actions and model methods, prefer explicit type protection on all function and model arguments.
- **Models:** Always define strict return type hints for relationships (e.g., `public function user(): BelongsTo`).

## 🎨 Frontend Stack Decision Matrix
- Select the best tool for the specific feature requirement:
    - **Blade + Alpine.js:** Default for content-heavy, SEO-focused, or simple CRUD pages.
    - **Livewire:** Use for real-time, highly reactive UI components without full SPA overhead.
    - **Inertia.js + Vue/React:** Use only for highly complex, client-side heavy single-page applications.

## 🛢️ Database & Routing
- **Migrations:** Foreign keys must use constrained syntax: `$table->foreignId('user_id')->constrained()->onDelete('cascade');`
- **Routing:** Use controller tuple syntax: `Route::get('/profile', [ProfileController::class, 'show']);`
- **Grouping:** Group routes in api.php/web.php where possible for brevity.
- **Queries:** Avoid raw SQL unless _absolutely nessesary_ and then use PDO arguments for safety. Use Eloquent or the Query Builder securely.

## 🔒 Security
- **Log Viewer:** `opcodesio/log-viewer` exposes application logs. Its route must be gated behind authentication/authorization (e.g. `Gate` or middleware) and never left publicly accessible, in every environment including production.

## 🧪 Testing Requirements (PHPUnit)
- Use standard PHPUnit test classes (`tests/Feature` and `tests/Unit`).
- Use the `Illuminate\Foundation\Testing\RefreshDatabase` trait for database-dependent tests.
- Write Feature tests for all HTTP endpoints, verifying status codes and JSON/Blade structures.
- Write Unit tests for isolated Service and Action classes.
- No feature is complete unless the following passes: `ddev composer test`, `ddev composer phpstan`, and ensure Pint fixes all formatting via `ddev composer pint-fix`