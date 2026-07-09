# Foundation Build Prompt — Reusable Boilerplate Template (Ready to Execute)

> **How to use this template**
> This is a domain-agnostic prompt for generating the **foundation/skeleton** of a Laravel + Nuxt project. It carries no business domain — you fill that in later. Before running it, do a find-and-replace on these placeholders:
> - `{{APP}}` → your project's kebab-case short slug (used for the folder names `{{APP}}-be` / `{{APP}}-fe`, e.g. `acme`).
> - `{{PROJECT_NAME}}` → the human-readable project name (e.g. "Acme Platform"), used in titles and `product.md`.
> - `{{SEED_EMAIL}}` → the initial superadmin email to seed (e.g. `developer@example.com`).
> Everything else (roles list, brand colors, locale/timezone) has a sensible generic default called out inline — adjust per project, but the point is you *can* run it as-is.
>
> Scope of this document: build the **foundation/skeleton** of two applications (`{{APP}}-be`, `{{APP}}-fe`), created as **sibling folders next to this docs folder** (i.e. `{{APP}}-be/` and `{{APP}}-fe/` at the repo root, not nested under the docs folder).
> **NOT included yet**: any business entities. Foundation = skeleton + auth + role/permission + user administration + infra (response/error/file/table) + FE shell + `design.md`.
>
> **Before starting**, confirm with the user: (1) local DB credentials/name to use for host-side testing, (2) any ports already in use on their machine (don't assume 8000/3306/6379/80 are free — make every port env-overridable regardless), (3) whether MySQL/Redis will be bundled in `docker-compose.yml` or provided externally (this build assumes **external**, see §10), (4) whether the FE should run SSR (universal) or SPA-only — this build assumes **SPA** (`ssr: false`), which has real architectural consequences (see FE §3).

---

## Principles (priority order, applies to BE & FE)

1. **DRY** → 2. **KISS** → 3. **Clean**.
   Don't over-engineer. Only introduce an abstraction when there are ≥2 real usages or an explicit requirement below.

**Documentation language: `CLAUDE.md`, `DESIGN.md`/`design.md`, and `PRODUCT.md`/`product.md` are always written in English**, in both `{{APP}}-be/` and `{{APP}}-fe/` — regardless of the app's own `id`/i18n content locale (user-facing product copy, a separate concern from developer docs). This applies from the first draft, not as a later revision — don't default to the app's content language for these files just because the surrounding app content is in that language.

---

## Locked decisions

| Topic | Decision |
|---|---|
| Frontend | **Nuxt (latest)** + Tailwind **v4** (via `@tailwindcss/vite`, not the `@nuxtjs/tailwindcss` module) + **shadcn-vue** |
| Frontend rendering mode | **SPA (`ssr: false`)**. No isomorphic/SSR concerns — this simplifies auth token storage (see FE §3) but means no server-rendered first paint; confirm this tradeoff is acceptable before assuming it |
| Backend | **Laravel (latest, v12)** — fall back to v11 only if Pulse/spatie/log-viewer don't support it yet |
| Auth | **Native JWT, framework-agnostic** (`php-open-source-saver/jwt-auth`), integrated with Spatie |
| Role model | **Only 1 active role at a time, user can switch** (not union). Active role = `active_role` claim in the JWT; switching = reissue token |
| Permissions & roles | **Dynamic in the database** (Spatie). PHP enums allowed for logic needs (e.g. `RoleCode`, statuses). Extend Spatie's `Role`/`Permission` models with thin subclasses (bound via `config/permission.php`) so they can share the same `HasQueryFilters` trait as everything else — don't use Spatie's models directly if list endpoints need search/sort/filter on them. Permission also gets a **`description` column** (nullable string) explaining what it gates — this is shown in both the Role permission-picker and the Permission admin screen, not just the bare `resource.action` name |
| Role display name | **Role also gets a `label` column** (nullable string, alongside `name`) from the start — `name` stays the technical code used for `hasRole()`/gating/JWT claims and must never be user-facing; `label` is the human-readable string (e.g. `name="admin"` → `label="Administrator"`) that every UI surface renders instead. This includes: the Roles admin list/create/edit form, the role permission-count dialog title, the FE role-switcher dropdown, and the dashboard's "active role" badge — `GET /auth/me` must return `roles` as `{name, label}` objects (not bare strings) plus an `active_role_label` alongside `active_role` so the FE never has to fall back to displaying the raw code. Seed labels via the existing `RoleCode::label()` enum method (already written for this) rather than a second hardcoded list. Falling back to `name` when `label` is null is fine, but don't skip adding the column/plumbing "for later" — doing it after the fact means re-touching every one of those UI surfaces individually |
| User/Role/Permission administration | **Part of the foundation, not a business module.** Staff account management (CRUD users incl. role & branch assignment, CRUD roles incl. permission assignment, **full CRUD** on permissions incl. `description`, read-only branch list) is infrastructure the moment there's more than one staff account — build it now, gated behind `users.view`/`users.manage`/`roles.view`/`roles.manage`/`permissions.view`/`permissions.manage` permissions (superadmin only by default). Permissions are not purely code-defined/read-only in this build — operators can add new ones through the UI (the codebase's own `can:` middleware calls are still the actual enforcement, a permission row with no matching `can:` check anywhere just does nothing yet) |
| Backend file organization | **Group by module, not by type.** Every entity's Route/Form-Request/Controller/Service/Model lives together under `app/Modules/{Entity}/...` (e.g. `app/Modules/User/{Http/Controllers,Http/Requests,Services,Models,Routes}`), namespaced `App\Modules\{Entity}\...` — **not** Laravel's default scattered `app/Http/Controllers`, `app/Services`, `app/Models`. Root `routes/api.php` is a thin loader (`require app_path('Modules/{Entity}/Routes/api.php')` per module), never holds `Route::` calls directly. Only genuinely shared/cross-module infra stays outside `app/Modules` (base `Controller`/`Service`, `HasQueryFilters`, `BelongsToBranch`, `ApiResponse`, middleware, `QueryBuilderService`, `FileService`, `MenuRegistry`, `CurrentBranch`). See BE §1a |
| Menu | **Menu list constant in BE code.** BE decides which menus role X gets (menu→permission mapping). FE renders the menu from the BE response, grouped into sidebar sections on the FE side (see FE §1) |
| Multi-tenant / scoping | **Branch scoping** (a generic per-tenant/per-location scope) — global scope + `BranchScope` middleware, set up in the foundation. This needs a minimal real `branches` table + `branch_user` pivot to scope against (not business data, just the infra's own test fixture — code/name/is_active is enough). If your project has no multi-location requirement, this still serves as a working example of a query scope you can delete or repurpose |
| Soft delete | Most entities use `SoftDeletes` |
| Language | **Default locale via i18n (BE & FE)** — this template defaults to Indonesian (`id`), change per project. On the BE, a non-English default means **actually publishing and translating `lang/{locale}/*.php`** (`validation.php`, `auth.php`, `passwords.php`, `pagination.php`) via `php artisan lang:publish` — Laravel ships no non-English translations out of the box, so `APP_LOCALE={locale}` alone still renders raw keys like `validation.required` for any validation error until these files exist |
| Timezone | Project default (this template uses `Asia/Jakarta`; change per project) |
| API versioning | **None** (plain `/api/...` path) |
| Testing | **Later** (not part of this foundation) |
| BE runtime | **Docker + docker-compose, FrankenPHP + Laravel Octane** (worker mode, PHP version = latest stable tag of the `dunglas/frankenphp` image), for both development and deployment. Full detail in §10 |
| Initial scaffolding | Project scaffolding (`laravel new`, `composer require`, etc) may use the **host machine's PHP/Composer** (faster). Once the skeleton exists, **day-to-day development & deployment go through Docker** |
| Design workflow | Install the **`impeccable`** npm package in `{{APP}}-fe` (`npm install --save-dev impeccable`) and its Claude skill (`npx impeccable skills install -y --providers=claude --scope=project`), then run its `init` flow to produce `PRODUCT.md`/`DESIGN.md` and its `polish` flow for a final visual QA pass. See FE §7 |

---

# BACKEND — `{{APP}}-be`

Create under folder `{{APP}}-be/`. Latest Laravel, fresh install.

## Architecture & separation of concerns

Required flow: **Routes → Request (validation) → Controller → Service → Model**.
- Controllers stay thin: orchestration only (call the Service, return the standard response). No business logic / queries in the Controller.
- All input validation goes through **Form Requests**, never inline in the Controller.
- Base classes: `App\Services\Service` (base), `App\Http\Controllers\Controller` (base with response helpers).

## 1a. File organization: module-grouped, not type-grouped

Do **not** use Laravel's default layout of one big `app/Http/Controllers/`, one big `app/Services/`, one big `app/Models/` directory holding every entity. Instead, group **by module** — every file belonging to one entity/concern lives together:

```
app/Modules/{Entity}/
  Http/Controllers/{Entity}Controller.php   (namespace App\Modules\{Entity}\Http\Controllers)
  Http/Requests/Store{Entity}Request.php    (namespace App\Modules\{Entity}\Http\Requests)
  Services/{Entity}Service.php              (namespace App\Modules\{Entity}\Services)
  Models/{Entity}.php                       (namespace App\Modules\{Entity}\Models)
  Enums/...                                 (module-specific enums, e.g. RoleCode lives in the Role module)
  Routes/api.php                            (plain top-level Route:: calls, no <?php return wrapper — see below)
```

Foundation modules: `Auth`, `User`, `Role`, `Permission`, `Branch`, `Health`. Root `routes/api.php` is only a loader:

```php
<?php
require app_path('Modules/Health/Routes/api.php');
require app_path('Modules/Auth/Routes/api.php');
require app_path('Modules/User/Routes/api.php');
require app_path('Modules/Role/Routes/api.php');
require app_path('Modules/Permission/Routes/api.php');
require app_path('Modules/Branch/Routes/api.php');
```

Never add a `Route::` call directly to the root `routes/api.php` — add it to the relevant module's `Routes/api.php` and register that file above if it's a new module.

**Stays shared, outside any module** (used across ≥2 modules): base `Controller`/`Service`, `App\Models\Concerns\{HasQueryFilters,BelongsToBranch}`, `App\Models\Scopes\BranchScope`, `App\Services\{QueryBuilderService,FileService}`, `App\Support\*` (`ApiResponse`, `Menu\MenuRegistry`, `Branch\CurrentBranch`), `App\Http\Middleware\*`. Cross-module references (e.g. the `Auth` module's service using the `User` module's model and the `Role` module's model) are normal and expected — don't duplicate a model to avoid an import.

PSR-4 autoloading needs **no composer.json changes** for this (`App\` → `app/` already covers `app/Modules/...` recursively) — just run `composer dump-autoload` after adding new namespaced classes, since the optimized/classmap autoloader used in this stack doesn't discover new files automatically otherwise.

**Gotcha — renaming/moving a model used in a polymorphic relation**: Spatie's `model_has_roles`/`model_has_permissions` pivot tables store the model's class name as a **plain string** (`model_type`) at the time the relation was created. If `User` (or any model on the other end of a Spatie `HasRoles`/`HasPermissions` morph relation) ever moves namespace — including this exact module refactor, if you build the foundation without the module structure first and migrate to it later — every existing pivot row silently stops matching (`$user->roles` comes back empty, login fails with a "user has no role" error even though the DB rows are still there). Avoid this from the start by registering an explicit morph map in `App\Providers\AppServiceProvider::boot()`:
```php
Relation::enforceMorphMap(['user' => \App\Modules\User\Models\User::class]);
```
If you build with the module structure from day one (recommended, per this prompt), set this up up-front and there's nothing to backfill. If you're retrofitting an existing non-modular app into this structure, you'll additionally need to update existing `model_has_roles`/`model_has_permissions` rows' `model_type` column from the old FQCN to the new morph alias (a one-off `DB::table(...)->where('model_type', 'App\\Models\\User')->update(['model_type' => 'user'])` per pivot table) after adding the morph map.

## 1. Auth (native JWT)

- Install & configure `php-open-source-saver/jwt-auth`. The `api` guard uses the `jwt` driver (make it the app's **default guard**, not `web`).
- Foundation endpoints: `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh`, `GET /auth/me`, `POST /auth/switch-role`.
- JWT payload stores the active `active_role` + active `branch_id`. `switch-role` issues a new token with a different `active_role` (only among roles the user actually has) and an optional `branch_id` (validate the user actually has access to that branch).
- `GET /auth/me` returns: user, list of roles the user holds, `active_role`, `branch_id`, permissions **for the active role only** (not the union of all the user's roles), and a **menu tree** already filtered by those permissions.
- `User` model: implement `JWTSubject`, use Spatie's `HasRoles`. Add identity fields beyond the Laravel default that a future-proof auth foundation benefits from: `phone` (nullable, unique), `auth_provider` (enum-ish string modeling where the account originated: `external` / `internal` / `both`, default `internal`), `external_user_id` (nullable, unique — reserved for a future migration where users are provisioned/authenticated by an external system), `is_active` (boolean, default true), `password` **nullable** (a user created via external webhook before they ever set a password), plus `SoftDeletes`. If your project has no external-provisioning story, keep these columns anyway (they're cheap and future-proof) or drop `auth_provider`/`external_user_id` — they're the one part of the User model that's a pattern, not a hard requirement.

## 2. Roles, Permissions, Menu

- Use **spatie/laravel-permission**. Roles & permissions are seeded into the DB.
- Initial roles (generic starter set — replace with your project's roles): `superadmin`, `admin`, `staff`. PHP enum `App\Modules\Role\Enums\RoleCode` (module-grouped per §1a) for code references — this enum is a reference for logic (e.g. "is this the superadmin role"), **not** a hard limit on what roles can exist; the system stays dynamic (new roles can be created via the admin UI in §2a).
- **Menu registry constant in code** (e.g. `App\Support\Menu\MenuRegistry`): an array of menu entries (i18n label key, icon, `route` [nullable — `null` means "this is a group header with children, not a clickable page"], required permission, `children`). The endpoint returns the menu filtered by the active role's permissions, dropping any group whose children all get filtered out (don't leave an empty group header visible). There is no menu table — the menu itself is static; only the menu→permission mapping decides visibility.

## 2a. User/Role/Permission administration (foundation, not a business module)

Build full CRUD now, following the same Routes→Request→Controller→Service→Model pattern as everything else:

- **Users**: list (search by name/email/phone, filter by `is_active`), create (name, email, phone, password, roles[], branch_ids[], default_branch_id), update (same, password optional), delete (soft). Syncing roles uses Spatie's `syncRoles()`; syncing branches uses a `branch_user` pivot with an `is_default` flag.
- **Roles**: list (with a `users_count` and the role's permission names), create (name + permissions[]), update (rename + `syncPermissions()`), delete.
- **Permissions**: **full CRUD**, not read-only — list (search by name/description), create (name + `description`), update (rename + re-describe), delete (Spatie's own migration already puts `cascadeOnDelete()` on the pivot foreign keys, so deleting a permission cleans up its role/user assignments automatically, no manual cleanup needed). `description` is a plain nullable string column added on top of Spatie's base `permissions` table via a small follow-up migration.
- **Branches**: read-only list endpoint for now (full branch CRUD is a future master-data module; this just gives the Users admin screen something to populate a branch picker from).
- Gate every mutating route behind Laravel's `can:` middleware using the relevant permission (Spatie auto-registers a `Gate::before` hook so `can:permission-name` works without manually defining gates).

## 3. Standard API Response

Build `App\Support\ApiResponse` with **two styles** (static shortcuts for the common case + a builder for complex cases):
- Static: `ApiResponse::success($data, $message, $status)`, `ApiResponse::error($message, $status, $errors)`, `ApiResponse::paginate($paginator)`.
- Builder (optional): `ApiResponse::make()->data()->message()->meta()->status()->build()`.
- Consistent envelope: `{ "success": bool, "message": string, "data": mixed, "meta": object|null, "errors": object|null }`.
- `paginate()` nests pagination info **inside `data`**, not `meta`: `data = { rows: [...items], current_page, per_page, total, last_page }`, `meta` stays `null` for paginated responses (reserved for the builder path's ad-hoc metadata instead). This keeps the items and their pagination info bundled together rather than split across `data`/`meta`.

## 4. Exception handling & logging

- Override the exception handler (Laravel 12: `bootstrap/app.php` `->withExceptions(...)`) so that **every exception** on `/api/*` requests renders as the standard JSON envelope (`ApiResponse::error`).
- Mapping: `ValidationException` → 422 + `errors`, `AuthenticationException` → 401, `AuthorizationException`/403 → 403, `ModelNotFoundException`/`NotFoundHttpException` → 404, everything else → 500 (generic message in production, full detail in the logs).
- Better logging: include request id, user id, endpoint, and stack trace at `error` level. Never leak internal detail into the response in production.
- Also call `$middleware->redirectGuestsTo(fn () => null)` (or equivalent) in `bootstrap/app.php` — without it, an unauthenticated request to a protected `/api/*` route can throw a `RouteNotFoundException` while Laravel's default `Authenticate` middleware tries to redirect to a `login` **named route** that doesn't exist in an API-only app, producing a confusing 500 instead of a clean 401.

## 5. Query features (list endpoints)

A trait at the **Model level** so any entity list automatically supports **pagination + search + sort + filter**:
- `App\Models\Concerns\HasQueryFilters` (or similar name). Models declare `$searchable`, `$sortable`, `$filterable`.
- `$searchable` may reach across **relations** (e.g. `author.name`) → auto `whereHas`.
- A `QueryBuilderService`/scope reads the standard query params: `search`, `sort` (e.g. `-created_at`), `filter[...]`, `page`, `per_page`, and returns a paginator.
- Everything goes out through `ApiResponse::paginate`.

## 6. File handling

- Use Laravel's `Storage` (driver set via `.env` `FILESYSTEM_DISK`: local/s3/minio — **swap drivers without touching code**).
- Add a thin `App\Services\FileService` **for business standardization** (not driver abstraction): file naming, per-entity path, visibility, validation, returned URL. All uploads go through this service.

## 7. Branch scoping

- `App\Http\Middleware\BranchScope` + a global scope for models with `branch_id` (implement the global scope as its own class, e.g. `App\Models\Scopes\BranchScope`, and a `App\Models\Concerns\BelongsToBranch` trait that applies it + auto-stamps `branch_id` on create). Superadmin bypasses it (access to all branches — driven by the `active_role` claim, not a DB flag). The middleware reads `active_role`/`branch_id` from the parsed JWT and populates a small request-scoped `CurrentBranch` singleton that the global scope reads.
- This needs the minimal `branches` + `branch_user` tables described in the locked-decisions table — not a business entity, just what the scoping infra needs to prove itself against.

## 8. Observability

- **Laravel Pulse** installed, guarded by **basic auth from `.env`**.
- **Log Viewer** (`opcodesio/log-viewer`, ref: https://arunas.dev/log-viewer-for-laravel/) installed, guarded by **basic auth from `.env`**.
- Implement the basic-auth guard as one reusable middleware (e.g. `App\Http\Middleware\EnvBasicAuth`, usage `env.basic-auth:PULSE` / `env.basic-auth:LOG_VIEWER`) rather than two separate ad-hoc checks.
- **Health check** endpoint (`GET /api/health` → app/db/redis status, 503 if anything is down).

## 9. Config & conventions

- Soft delete on most models.
- Timezone & locale set to the project defaults (this template: `Asia/Jakarta`, locale `id`) — remember to actually publish/translate `lang/{locale}/*.php` if the default locale isn't English (see locked-decisions table).
- Seeders: roles, permissions (including the admin permissions from §2a, assigned to superadmin only), a seed branch, and an **initial user** `{{SEED_EMAIL}}` (role `superadmin`, assigned to the seed branch as default), password from `.env` `SEED_SUPERADMIN_PASSWORD` (default `password`).
- Full `.env.example`: DB, Redis, JWT secret, `FILESYSTEM_DISK` + S3/MinIO credentials, Pulse basic-auth, Log Viewer basic-auth, `SEED_SUPERADMIN_PASSWORD`, plus every Docker-related var below.

## 10. Docker & Deployment (FrankenPHP)

- **Initial scaffolding may use the host's Composer/PHP** (`composer create-project laravel/laravel`, `composer require ...`) to speed things up. Once the skeleton exists, **run & develop through Docker** — don't depend on the host PHP after that.
- **MySQL and Redis are NOT bundled in `docker-compose.yml`** — the app always connects to externally-provided instances (a local host service, a managed DB, whatever the deploy target has). Point `DB_HOST`/`REDIS_HOST` at `host.docker.internal` when the instance runs on the host machine, or at a real remote host otherwise. Because host-side `artisan` (run outside Docker, e.g. for quick migrations) needs a *different* value for these hosts than the containers do (`127.0.0.1` vs `host.docker.internal`), don't try to force one `.env` value to serve both: override `DB_HOST`/`DB_PORT`/`REDIS_HOST`/`REDIS_PORT` specifically for the containers via `docker-compose.yml`'s `environment:` block (e.g. reading `DOCKER_DB_HOST`/`DOCKER_REDIS_HOST` env vars with `host.docker.internal` as the default), and leave the plain `DB_HOST`/`REDIS_HOST` in `.env` for host-side use.
- **Default `CACHE_STORE`/`SESSION_DRIVER` to `file`/`database`, not `redis`**, unless Redis is confirmed available. `php-open-source-saver/jwt-auth`'s token blacklist reads the cache store on every authenticated request — if `CACHE_STORE=redis` but the `redis` PHP extension isn't installed in the image, or no Redis server is actually reachable, every authenticated endpoint (including `/auth/me`) 500s with either "Class Redis not found" or a connection error. If Redis genuinely is needed later, it must be added explicitly to the Docker image (`pecl install redis && docker-php-ext-enable redis` — phpredis is **not** bundled in the `dunglas/frankenphp` base image) and a real reachable server confirmed first.
- Setup model: **FrankenPHP + Laravel Octane, running in worker mode, with the source code bind-mounted** so changes are picked up without rebuilding the image. Details:
  - **Multi-stage `Dockerfile`**:
    - `base`: the `dunglas/frankenphp` image (use the latest stable PHP tag available — check the current tag on Docker Hub, don't pin an old version; e.g. `dunglas/frankenphp:1-php8.5` at time of writing). **Check which PHP extensions the base image already ships before installing anything** — recent `dunglas/frankenphp` images already bundle `mbstring`, `xml`/`dom`/`simplexml`, and `opcache` built in (`php -m` inside the image confirms this). Re-installing those via `docker-php-ext-install` breaks the build: `mbstring`/`xml` fail on missing `libonig-dev`/`libxml2-dev` dev headers, and re-installing `opcache` specifically tends to fail under parallel `-j"$(nproc)"` builds with `cp: cannot stat 'modules/*'`. Only actually install what's missing: typically `pdo_mysql`, `bcmath`, `gd` (plus its own `--with-freetype --with-jpeg` config and `libpng-dev`/`libfreetype6-dev`/`libjpeg62-turbo-dev`), `zip` (`libzip-dev`), `intl` (`libicu-dev`), `pcntl` — and skip the `-j` parallelism flag on `docker-php-ext-install` if extensions fail intermittently. Copy Composer into the image (`COPY --from=composer:2 ...`), inject a custom `php.ini` (memory_limit, upload_max_filesize, post_max_size — via a `php-config/custom.ini` file copied into `conf.d`).
    - `dev`: run `php artisan octane:start --server=frankenphp --caddyfile=/etc/caddy/Caddyfile --host=0.0.0.0 --port=${CADDY_HTTP_PORT:-80} --admin-port=2019 --workers=${OCTANE_WORKERS:-auto} --max-requests=${OCTANE_MAX_REQUESTS:-500} --watch` (wrap in `sh -c "..."` so the env vars actually expand). **Every flag here matters**: without `--host=0.0.0.0` the server only binds loopback inside the container and nothing outside it can reach it; without an explicit `--port=`, Octane defaults to `8000` regardless of what the Caddyfile itself says, so the exposed container port silently receives nothing; without an explicit `--admin-port=`, Octane computes it as `2019 + (port - 8000)`, which goes **negative and throws** the moment `port` is anything below `1981` (e.g. the common choice of port `80`). `--watch` is what makes Octane restart the worker automatically whenever a file changes, which is what gives the hot-reload effect.
    - `prod`: same command **without** `--watch`, plus `php artisan config:cache && php artisan route:cache` run first as part of the startup command (not baked into the image), and `composer install --no-dev --optimize-autoloader` at build time.
    - **Source code is never `COPY`'d into the image in either stage** — bind-mounting is the standard for **both dev and prod** (the image only contains the PHP/FrankenPHP runtime + extensions + vendor dependencies if baked separately). Deploying to prod still means mounting the volume from the host/server (e.g. after a `git pull` or a CI artifact checkout), not baking code into the image via `COPY`.
  - **`Caddyfile`**: configure Caddy in FrankenPHP's **worker mode** (not the classic php-fpm-like mode). The most reliable approach is to closely mirror Octane's own generated stub (`vendor/laravel/octane/src/Commands/stubs/Caddyfile`) rather than writing a fully independent config from scratch, because Octane's `octane:start` command always passes a specific set of env vars into the FrankenPHP process regardless of whether a custom `--caddyfile` is supplied (`CADDY_GLOBAL_OPTIONS`, `CADDY_SERVER_ADMIN_HOST`/`CADDY_SERVER_ADMIN_PORT`, `CADDY_SERVER_WORKER_DIRECTIVE`, `CADDY_SERVER_WATCH_DIRECTIVES`, `CADDY_SERVER_SERVER_NAME`, `CADDY_SERVER_LOG_LEVEL`, `CADDY_SERVER_EXTRA_DIRECTIVES`) — reference those exact variable names in the custom Caddyfile (via `{$VAR}` placeholders) so the two stay in sync, then layer in any project-specific hardening on top (e.g. a `respond 404` block blocking `/storage/*`, `/vendor/*`, `/.env*`, `/.git/*`).
  - **`docker-compose.yml`**:
    - App service: built from the Dockerfile, `target: ${DOCKER_TARGET:-dev}`, **`volumes: - .:/app`** (mounts the whole source into the container — standard for **both dev and prod**; this is what enables hot-reload in dev, and in prod it means deployment = update the source on the host then restart the container, no image rebuild). Map the exposed host port through an env var too (`"${APP_PORT:-8000}:${CADDY_HTTP_PORT:-80}"`) so host and container ports can be tuned independently — **check the host machine for existing services on the default ports before assuming they're free** (8000, 3306, 6379, and 80 are all common collision points on a dev machine already running other projects).
    - `scheduler` (`php artisan schedule:work`) and `queue` (`php artisan queue:work`) services — built from the same image, different command, **same volume mount**. These don't serve HTTP, so **disable the inherited `HEALTHCHECK`** for them (`healthcheck: disable: true`) — otherwise they sit permanently "unhealthy" since there's nothing to answer the healthcheck's HTTP probe.
    - No `mysql`/`redis` services (see above) — `extra_hosts: - host.docker.internal:host-gateway` instead, so containers can reach host-run services.
    - `OCTANE_WORKERS`, `OCTANE_MAX_REQUESTS`, `CADDY_HTTP_PORT`, `DOCKER_TARGET`, `DOCKER_DB_HOST`/`PORT`, `DOCKER_REDIS_HOST`/`PORT` all env-driven with sane defaults.
  - **`php-config/custom.ini`**: overrides `memory_limit`/`upload_max_filesize`/`post_max_size` (generous limits for document/file uploads).
  - Laravel **Octane** is required (`laravel/octane` + the `frankenphp` driver) — Octane is what runs Laravel as a worker/long-running process managed by FrankenPHP.
  - Docker `HEALTHCHECK` on the app service calls the `/api/health` endpoint (§8), using the same `$CADDY_HTTP_PORT` var (wrap in `sh -c "..."` for expansion).
  - `.dockerignore` so `vendor/`, `node_modules/`, `.env`, `storage/logs/` don't end up in the build context/image.
- **Deployment update flow** (document this clearly in README/CLAUDE.md): `git pull` on the server → if `composer.lock` changed, run `composer install` inside the container (`docker compose exec app composer install --no-dev --optimize-autoloader`) → run pending migrations (`docker compose exec app php artisan migrate --force`) → `docker compose restart app scheduler queue` to reload the Octane workers with the new code. **No image rebuild needed** for a plain code update — rebuilding the image is only needed for runtime changes (new PHP extension, PHP version bump, etc).
- Also document: `docker compose up -d`, switching target dev↔prod (`DOCKER_TARGET`), and how to shell into the container to run `artisan` commands (e.g. `docker compose exec app php artisan migrate`).

## 11. BE Deliverables

- `CLAUDE.md` in `{{APP}}-be/` (architecture, conventions, how to add a new entity/endpoint following the Routes→Request→Controller→Service→Model pattern, how to use `ApiResponse` & `HasQueryFilters`, the Docker gotchas from §10 so they aren't rediscovered the hard way next time).
- **Claude skill(s)** as needed, e.g. a `new-crud-resource` skill that generates the full stack (migration+model+request+controller+service+route) following the conventions.
- **`product.md`** in `{{APP}}-be/`: a product-facing description from the backend's perspective — what {{PROJECT_NAME}} is, the BE service's role, a summary of modules & endpoints (existing + a roadmap section for future business modules), roles, core flows, and any integrations (e.g. external webhooks, if applicable). Product/functional-oriented, not code detail.

---

# FRONTEND — `{{APP}}-fe`

Create under folder `{{APP}}-fe/`. Latest Nuxt, Tailwind v4, shadcn-vue.

## 1. UI & components

- **shadcn-vue as the base**. Prefer shadcn components first (`npx shadcn-vue@latest add <component>`). Icons come from **`@lucide/vue`** (the current shadcn-vue CLI default) — not the deprecated `lucide-vue-next`.
- Complex components get **recomposed** into simple, ready-to-use wrappers (a single call site). Top priority: a **server-side DataTable** (pagination + search + sort + filter from the server, contract following the BE query params & envelope from BE §5), with a checkbox selection column and a single kebab (⋮) icon per row opening a dropdown for row actions (edit/delete) — not adjacent text buttons.
- UI must be **modern, clean, rich, stunning** but not generic — see §7 for the concrete design-system approach and anti-patterns to avoid. Dark mode supported.
- **Sidebar**: grouped navigation (a search-filter input at top; items grouped under small uppercase section labels — ungrouped/flat menu items collapse into one implicit "main" section, items with children get their own section named after the group), collapse toggle lives in the sidebar header (not the topbar), and a user identity card (avatar/name/email) pinned to the sidebar **footer** that opens a dropdown for role-switching and logout.
- **Header**: a breadcrumb ("Section / Page", driven by each page's own `definePageMeta({ breadcrumb: { section, page } })` — not auto-derived from the URL, so labels always match the BE-driven menu labels), plus icon-only utility actions on the right (dark mode toggle, notifications). No page title, no user avatar here (that's in the sidebar footer now).
- **Nuxt component auto-import gotcha**: Nuxt auto-prefixes components by their subfolder name by default — a component at `components/app/DataTable.vue` resolves as `<AppDataTable>`, not `<DataTable>`, unless `nuxt.config.ts`'s `components` array explicitly disables it per directory (`{ path: '~/components/app', pathPrefix: false }`, same for `~/components/ui`). Set this up from the start; the failure mode is silent (Vue only logs a "Failed to resolve component" warning, it doesn't throw), so it's easy to build several components before noticing none of them render.
- **DataTable must read as a single card, not a bare `<table>` on the page background**: wrap the table + its pagination footer together in one `rounded-xl border bg-card shadow-sm` container (pagination bar as a `border-t` footer strip inside that same container, not floating separately below it). Give the header row a distinct band (`bg-muted/60` or similar) so it's visually distinct from body rows at a glance — a header that's only distinguished by font-weight reads as "no contrast" even though the text itself is technically readable. Don't set `--border`/`--input` HSL lightness above roughly 85-88% in a light theme — anything lighter and row/cell borders visually disappear against a white card.
- **Pagination**: hide the pagination control entirely when there's only one page (`meta.last_page <= 1`) — showing four inert First/Prev/Next/Last buttons for a one-page list reads as broken, not just unnecessary. When shown, give the prev/next/first/last buttons a visible `border` (they default to a borderless `ghost` variant that's nearly invisible against a white card) and prefer compact icon-only buttons + a plain `current/last` page indicator over icon+text-label buttons, which cost far more horizontal space than they're worth in a dense admin table.
- **Tables must be responsive by default**: the DataTable's own scroll container (`overflow-x-auto` wrapping the `<table>`, inside the outer card) handles narrow viewports — verify at a phone-width viewport (~375px) that the table scrolls horizontally inside its card rather than blowing out the page layout, for every DataTable usage, not just the first one built.
- **Permission picker (in the Role create/edit form) must scale past a handful of permissions**: never render permissions as one long flat checkbox list. Group them (by the part of the name before the first `.`, e.g. `users.view`/`users.manage` → group `users`), each group collapsible with a header showing a checked-count badge and a "select all in this group" checkbox, plus a search input above the groups that filters by name/description and hides empty groups. Show each permission's `description` as small helper text under its name, not just the bare `resource.action` string.
- **Role list/detail must not render every permission as inline badges either** — a role with many permissions turns the Roles table into a wall of pills. Show a permission **count** (as a button/link, e.g. "12 permissions — view") that opens a small dialog listing the role's permissions grouped the same way as the picker above, rather than inlining them in the table row.
- **Every place a role is shown to a user must use its `label`, never the raw `name` code** (see the "Role display name" row in Locked decisions) — the Roles table's name column, the permission-count dialog's title, the role-switcher dropdown in the sidebar footer, and the dashboard's active-role badge. A reasonable pattern for the admin list/edit form specifically: show `label` as the primary bold text with the technical `name` as a small muted suffix next to it (so admins can still see/copy the code), rather than only showing one or the other.

## 2. Colors (easy to change)

- Set a Primary and Secondary brand color as **placeholders you swap per project** — this template defaults to Primary `#4F46E5`, Secondary `#0F172A` (neutral indigo/slate; replace with the project's brand). Define these as **CSS variables / Tailwind tokens** in one place (as accurate HSL conversions of those exact hex values — double check the conversion, an off-by-a-few-degrees rounding error is easy to introduce and hard to notice visually) so changing colors only requires editing one file.
- Page background should be a very light **tinted gray**, not pure white, with cards in pure white — this is what gives cards visual depth via contrast rather than needing heavy box-shadows.
- Verify actual WCAG AA contrast ratios for the chosen palette numerically (don't eyeball it) — especially muted/secondary text against both the page background and the card background.

## 3. Data & auth layer

- **Pinia** for state: `auth` (user, roles, `activeRole`, `branchId`, permissions, menu), `branch` (active branch, derived from `auth`), UI (sidebar collapsed state).
- **Token storage**: if the app runs SPA-only (`ssr: false`, the default per this build — see the top of this document), **do not use `useCookie()`** for the auth token. Calling `useCookie()` fresh inside a Pinia store action *after crossing an `await` boundary* (e.g. a nested `await fetchMe()` call inside `login()`) can silently lose Nuxt's app/request context and return a detached cookie ref that never actually syncs to `document.cookie` — there's no error, the ref just quietly stops being shared with the next composable call that reads it, which manifests as `/auth/me` always 401-ing right after a successful login. Use a plain **module-level singleton `ref` backed by `localStorage`** instead (a small `useAuthToken()` composable that both the auth store and the API client import) — it has no Nuxt-context dependency at all, so it can't hit this failure mode. If the project later needs SSR, token storage needs to be re-designed and re-validated from scratch, not just flipped back to `useCookie` with `ssr: true`.
- `useApi` composable (wraps `$fetch`/ofetch): **baseURL & access token handled automatically** — components/pages never need to pass the token or baseUrl manually. Automatically parses the BE envelope, and **handles errors globally** (toast) from the standard error format. Provide a separate `paginated()` method (vs. the plain `get()`) for list endpoints, typed so `data` is `{ rows: T[], current_page, per_page, total, last_page }` (pagination info lives inside `data`, not `meta` — see BE §3) — callers destructure `data.rows` and the pagination fields directly, without re-parsing the envelope themselves.
- Auth flow: store the token, route middleware guards (redirect when not logged in / lacking access), token refresh, and **role switching** (call BE, update the store, re-fetch the menu).
- **Menu rendered from BE** (`/auth/me` → menu tree). FE never hardcodes the menu list; it only renders the tree (grouped per §1) and maps icons/routes.
- **Delete-confirmation dialogs**: don't clear the "item pending deletion" ref from inside the dialog's `@update:open` handler. A confirm/destructive action button inside an `AlertDialog` closes the dialog as part of the *same click* that fires the confirm handler, and the two handlers' execution order isn't guaranteed — clearing the target ref in `update:open` can race ahead of the confirm handler actually reading it, silently no-op-ing every delete. Use a separate boolean (`deleteDialogOpen`) for the dialog's `v-model:open`, and only null out the target ref inside the confirm handler itself, after the delete call succeeds.

## 4. i18n

- `@nuxtjs/i18n`, **default locale = project default** (this template: `id`, Indonesian). All labels go through i18n keys.

## 5. Tables

- All pagination/search/sort/filter is **server-side** via the reusable DataTable component (see §1 for the checkbox-column + kebab-menu conventions).

## 6. FE Deliverables

- `CLAUDE.md` in `{{APP}}-fe/` (structure, how to use `useApi`, how to build a new page with a BE-driven menu, how to use the DataTable, shadcn-vue component conventions, the two gotchas from §1 and §3 called out explicitly so they aren't rediscovered).
- **Claude skill(s)** as needed (e.g. a page-scaffold + list-with-DataTable skill).
- **`design.md`** (or `PRODUCT.md`/`DESIGN.md` if produced via `impeccable`, see §7): the design system — color tokens (primary/secondary + how to change them), typography, spacing, core components (card/table/sidebar/breadcrumb styles per §1), dark mode, guidelines for "modern/clean/rich/stunning" **and concretely what to avoid** (see §7).
- **`product.md`** (or `PRODUCT.md`) in `{{APP}}-fe/`: a product-facing description from the frontend's perspective — what {{PROJECT_NAME}} is, the areas per role, a summary of pages & functions (existing + a roadmap section for future business modules), and core user flows. Product/functional-oriented, not code detail.

## 7. Design system workflow (`impeccable`) & anti-patterns to avoid

Install the **`impeccable`** npm package (`npm install --save-dev impeccable`) and its Claude skill (`npx impeccable skills install -y --providers=claude --scope=project`) early, not as an afterthought — it writes `PRODUCT.md`/`DESIGN.md` (note: on a case-insensitive filesystem like default macOS, `PRODUCT.md` and `product.md` are literally the same file, so this naturally replaces the plain lowercase deliverables from §6) and provides a `polish` command that runs a real anti-pattern detector against the rendered app plus a systematic visual QA checklist.

- If the installed skill doesn't show up for direct invocation mid-session, its instructions are just markdown at `.claude/skills/impeccable/SKILL.md` and `.claude/skills/impeccable/reference/*.md` — read and follow them manually (they tell you which helper scripts under `.claude/skills/impeccable/scripts/` to run and when).
- Before running the detector for a visual QA pass, **disable Nuxt DevTools** (`devtools: { enabled: false }`) — its floating overlay gets picked up by both screenshots and the anti-pattern scanner as if it were part of the app, producing false positives (unrelated colors, font sizes, radii that were never actually authored).
- Concrete anti-patterns this project must avoid (the specific "this looks AI-generated" tells, not just vague "make it nice"): gradient text/accents, small uppercase "kicker" labels floating above every section, identical icon+title+text card grids used as filler, hero-metric tiles (big number + tiny label) with no real data behind them, `border-left`/`border-right` colored stripes used as a status indicator (use a pill badge instead). Never fabricate dummy stats or charts without a real backing data source, even to match a visual reference.
- The login/auth screen is a legitimate, deliberate exception to a "restrained accent color" design rule if the project adopts one (e.g. "primary color ≤10% of any work-surface screen") — it's a single, infrequent, non-work-surface moment, so a bold full-color identity treatment there is a trust/brand cue, not decoration. Make any such exception explicit in `DESIGN.md` rather than silently contradicting a rule written elsewhere in the same file.

---

## Definition of Done (foundation)

- [ ] `{{APP}}-be` is organized **module-first** (`app/Modules/{Auth,User,Role,Permission,Branch,Health}/...`, `routes/api.php` a thin per-module loader) per §1a — not Laravel's default type-grouped folders.
- [ ] `{{APP}}-be` runs **via `docker compose up`** (FrankenPHP/Octane, dev target, connecting to an externally-provided MySQL/Redis): login as `{{SEED_EMAIL}}`, `/auth/me` returns role+permissions (active role only)+menu, role switching works (both rejecting a role the user doesn't have and accepting one they do), responses & errors are standardized (including a clean 401 for unauthenticated requests, not a 500), Pulse + Log Viewer are protected by basic auth, health check reports app/db/redis individually, the query-filter trait + FileService + BranchScope are ready, seeders run, scheduler & queue services are running (and not stuck "unhealthy" from an inapplicable HTTP healthcheck). User/Role/Permission CRUD works end-to-end (create/edit/delete for users, roles, **and permissions incl. description**, including role & branch assignment).
- [ ] `{{APP}}-fe` runs: login → dashboard shell, menu from BE (including a Permission admin entry), reusable server-side DataTable with checkbox column + kebab row actions, presented as a single card with a visibly-bordered/contrasted header and footer pagination (hidden entirely on single-page lists), verified responsive at phone width, `useApi` with no manual token passing (and no `useCookie`-related silent auth failures), i18n at the project default locale, dark mode, colors from tokens, grouped sidebar + breadcrumb header per §1, and the User/Role/Permission admin screens working against the BE CRUD above — including the grouped/searchable permission picker and the permission-count-not-inline-badges Roles list from §1.
- [ ] `CLAUDE.md` (BE & FE), skill(s) as needed, `DESIGN.md`/`design.md` (FE, ideally via `impeccable`), and `PRODUCT.md`/`product.md` (BE & FE) are all present.
- [ ] `lang/{locale}/*.php` published and translated on the BE if the default locale isn't English (validation errors actually read in that language, not raw keys).
- [ ] No business entities — pure foundation only (User/Role/Permission administration is infrastructure, not a business entity, and is in scope per the locked decisions above).
