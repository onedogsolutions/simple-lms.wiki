# Development

## Requirements

- WordPress 6.5+
- PHP 8.2+
- Node.js 20.19+ for asset builds
- Presto Player for video completion tracking
- Gravity Forms and Gravity PDF for verification and certificates
- WooCommerce or Paid Memberships Pro only when selected for access control

## Core plugin

```bash
npm install
npm run build
npm test
php tests/run.php
```

The build writes the React admin bundle and vanilla frontend assets under `build/`. The current core suite passes 69 assertions.

Key paths:

- `simple-lms.php` — plugin bootstrap and frontend asset enqueueing.
- `includes/` — native post types, relationships, access, progress, REST, settings, shortcodes, and Gravity Forms integration.
- `src/admin/` — React Settings and Curriculum Builder UI.
- `src/frontend/` — account and player-tracker assets.
- `tests/run.php` — dependency-free integration suite.
- `STATE.md` — current project status, verified identifiers, and approval gates.

## Migrator plugin

The migrator is maintained in the separate `simple-lms-migrator` workspace.

```bash
npm install
npm run build
npm test
php tests/run.php
```

The current migrator suite passes 301 assertions. Key paths:

- `simple-lms-migrator.php` — plugin bootstrap.
- `includes/class-content.php` — content analysis and Batches 1–2.
- `includes/class-native-progress.php` — canonical learner-state planning.
- `includes/class-native-progress-runner.php` — transactional Batch 3 execution.
- `includes/class-user-meta-transaction.php` — row locking and rollback support.
- `tests/run.php` — dependency-free integration suite.
- `STATE.md` — staging migration results and remaining gates.

## Validation

```bash
php tests/run.php
for file in simple-lms.php includes/*.php tests/*.php; do php -l "$file"; done
npm run build
```

Tests use WordPress stubs and do not require a database or staging access. Staging verification is a separate operational step and must remain read-only unless a write batch has been explicitly approved.

## Packaging

Build and package artifacts under `dist/`. These paths are ignored by Git. The migrator archive is `dist/simple-lms-migrator.zip` in its workspace and contains only the bootstrap, `includes/`, compiled `build/` assets, and `LICENSE`.
