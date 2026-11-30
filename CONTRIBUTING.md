# Contributing to Hitzordu

Thanks for helping. This guide covers setting up, running the checks, and sending a change.

## Set up

Follow [Getting started (development)](README.md#getting-started-development) in the README. It installs the PHP dependencies, builds the widget, and links the plugin into a local WordPress site.

## Run the checks

The same checks run in CI on every pull request. Run them before you push.

**PHP core** (`packages/core`, needs PHP 8.4 for the test tools):

```bash
cd packages/core
composer install
./vendor/bin/pest
```

**Widget** (`packages/widget`, Node 22):

```bash
cd packages/widget
npm ci
npm test
npm run build
```

`npm run build` writes the widget to `plugins/hitzordu/public/js`, which is not committed.

## Send a change

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change. Separate fixes, features, and tidy-ups.
3. Make sure all the checks above pass.
4. In the pull request, describe what you changed and why. For a visible change, add a screenshot.

## What to keep working

These are things the project already does. A change should not make any of them worse.

- **Keyboard and screen reader support.** The calendar is one tab stop with arrow-key navigation, unavailable days stay focusable with a spoken reason, focus moves to each step's heading, and status changes are announced. Check a widget change with the keyboard alone, and with a screen reader if you can.
- **Time zones.** Times are stored and sent as UTC and only converted for display, in the visitor's zone or the site's zone.
- **The server decides availability.** Slot rules (working hours, overrides, buffers, notice, window, existing bookings) are enforced by the API. The widget only shows what the API returns.
- **The core stays framework-free.** `packages/core` has no WordPress or Laravel code, so both backends can share it.
- **Safe input and output in the plugin.** Request data is validated or sanitised, database queries use `$wpdb->prepare()` or `$wpdb->insert()`, and output is escaped.
- **Translations.** PHP strings use the WordPress translation functions with the `hitzordu` text domain. Widget strings live in `packages/widget/src/lib/i18n.ts` and must exist in every language there; a test checks this.
- **The theming hooks.** The `--hitzordu-*` custom properties and the `day`, `button` and `input` parts are documented in the README, so sites may rely on them. Keep them working.
- **Tests with logic changes.** If you change slot rules, calendar maths, or the booking flow, add or update the tests that cover them.

## Licence

By contributing, you agree that your contributions are licensed under GPL-2.0-or-later, the same licence as the project.
