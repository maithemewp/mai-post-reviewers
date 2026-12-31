# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.1.4 is released (tag on `master`): the PHP guard, which turns the plugin off with a Dashboard notice on PHP older than 8.1 instead of a fatal. In place from earlier releases: PHPStan at level 5 with a day-one baseline (19 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, the fleet exclusion list in `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

## Next

- The baseline is mostly docblocks naming `HTML` and `WP_Terms` as return types, which are not PHP types. Fixing them to `string` and `WP_Term[]|false|WP_Error` clears most of it.

## Blocked / waiting on

Nothing.

## Verify

- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- No test suite. No Herd site symlinks this plugin.

## Gotchas

- `genesis_markup()` comes from Genesis, so PHPStan cannot see it. It is in the baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- `.distignore` and `.gitattributes` must stay byte-identical to mai-accordion's (the fleet source).
