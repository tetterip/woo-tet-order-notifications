# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.2] - 2026-12-08

### Fixed
- Settings: the Telegram token check no longer uses `$.trim()`, which jQuery 4 removes (WordPress 7.2 ships jQuery Migrate 3.6 ahead of jQuery 4, planned for WordPress 7.3).

### Changed
- Tested up to WordPress 7.2 (WooCommerce stays at 11.3: 11.4 is not out yet). Checked against the WordPress 7.2 changes that touch plugins (SVG admin menu and admin bar icons, jQuery Migrate 3.6 ahead of jQuery 4, script loader and REST API changes, client-side media processing).

## [1.0.1] - 2026-11-17

### Added

- Shared ttrp-common library 1.1.1: a one-time admin notice on what update checks send to plugins.ttrp.gr, a "Data and privacy" box on **ttrp.gr Plugins → All Plugins**, and a suggested paragraph for the WordPress privacy policy guide.

### Changed

- Documented why the plugin's own SQL (events table, uninstall) is safe, so the health check stops reporting it.
- Tested up to WordPress 7.1 and WooCommerce 11.3.

## [1.0.0] - 2026-11-05

### Added

- New-order notifications to Telegram (one or more chats), Slack, Discord and a generic JSON webhook (with optional HMAC signature). Sent in the background with Action Scheduler; failures are logged and added as an order note.
- One order is announced once, the first time it reaches a selected status (default: Processing, On hold). Orders awaiting payment, orders from before activation, orders older than 7 days and (optionally) orders created in the admin are skipped.
- Message title and body templates with tags (`{order_number}`, `{total}`, `{payment_method}`, `{customer_name}`, `{items}`…).
- "Send test message" per channel, using the values typed in the form and the latest order.
- Real-time alerts in wp-admin: pop-up on every admin page, chime, a recorded spoken message (Greek, English; AI voice) or the browser's voice for your own text, or your own sound file, optional repeat, desktop notifications, order count in the tab title. Per-role access and per-user mute from a bell in the admin bar.
- Greek translation.
