# Laravel AI Boilerplate

This repository is **not a runnable Laravel application** — it's a config-only
starting point for kicking off new Laravel 13 projects with an AI coding
assistant (e.g. Claude Code) doing the initial scaffolding under a fixed set
of best-practice rules.

## What's in here

| File | Purpose |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Authoritative architecture, style, testing, and security rules the AI assistant must follow for this project. |
| [`composer.json`](composer.json) | Pre-selected Laravel 13 dependencies (Larastan, Pint, Sail, Log Viewer, PHPUnit) and the composer script shortcuts (`phpstan`, `test`, `pint`, `pint-fix`) that `CLAUDE.md` requires to exist. |
| [`phpstan.neon`](phpstan.neon) | Larastan static analysis configured at strict level 8. |
| [`.ai-project-rules`](.ai-project-rules) | Pointer stub for tooling that expects this filename — `CLAUDE.md` is the single source of truth, this file must not duplicate it. |

No `app/`, `artisan`, `routes/`, `.env.example`, or `.ddev/` exist yet. Standing
up the actual application is the first task an AI assistant performs, using
the prompt below.

## Kickoff prompt

Use this prompt (unmodified) to have an AI assistant bootstrap a real Laravel
application from this boilerplate:

```markdown
# Task: Bootstrap Laravel 13 application from boilerplate config

This directory contains boilerplate config only — no Laravel skeleton exists yet
(no app/, artisan, routes/, .env.example, or .ddev/). Files already in place:
composer.json, phpstan.neon, CLAUDE.md, .ai-project-rules. Treat these as the
source of truth; do not overwrite their dependency versions or rules without asking.

Do the following, in order, stopping to ask if a step is ambiguous:

1. **Scaffold Laravel 13** into this directory without clobbering the existing
   config files. Reconcile the generated composer.json with the one already
   present (keep its extra dependencies and the phpstan/test/pint/pint-fix
   scripts) rather than replacing it wholesale.

2. **Set up DDEV** (`.ddev/config.yaml`) on PHP 8.5, with database driver
   chosen explicitly (ask if not specified — sqlite for simplicity vs
   mysql/postgres for parity with production).

3. **Environment bootstrap**: create `.env.example` and `.env`, run
   `artisan key:generate`, run migrations. Do this explicitly rather than
   relying on composer's `post-create-project-cmd` hook — that hook won't
   fire again once this becomes a real repo/clone target.

4. **Verify Larastan level 8 passes clean** on the generated skeleton
   (`ddev composer phpstan`). If the baseline has pre-existing framework-level
   noise, generate a baseline file rather than lowering the level.

5. **Scaffold `App\Actions` and `App\Services` directories** per CLAUDE.md's
   architecture rule, so the pattern exists before the first feature is built.

6. **Update this README.md** with DDEV setup/usage instructions, per
   CLAUDE.md's "General Development Guidelines" — install, migrate, test,
   static analysis, pint-fix commands — once the app is scaffolded.

7. **Add a Laravel-appropriate `.gitignore`** (vendor, node_modules, .env,
   storage/logs, etc.) if one doesn't already exist.

8. **Final verification gate** — do not report done until all three pass:
   `ddev composer test`, `ddev composer phpstan`, `ddev composer pint-fix`
   (confirm it made no further changes on a second run).

9. Commit the scaffolded result only after I review it — do not push.
```

## Once scaffolded

This section will be replaced with actual DDEV install/run/test instructions
once the application has been bootstrapped (see step 6 of the kickoff prompt
above).
