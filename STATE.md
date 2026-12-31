# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.2.5 is released. It adds the shared PHP guard (`php-guard.php`), which turns the plugin off with a notice on PHP older than 8.2.

- @wordpress/scripts 38. The rebuilt `build/` is identical to the one from 37.
- PHPStan at level 5 with a baseline (1 error).

## Next

Nothing planned.

## Blocked / waiting on

- 15 dev-only npm advisories come in through @wordpress/scripts 38.0.1. `npm audit fix` cannot clear them without `--force`. `npm audit --omit=dev` is clean.

## Verify

- `composer install && composer stan` reports no errors.
- No automated tests. By hand: insert an Image block, open the block sidebar's Settings tab, type a Media Credit, save and reload (no invalid-block warning). The front end shows `<span class="media-credit">Credit: ...</span>` inside the figure.

## Gotchas

- Typing in the Media Credit field writes `_media_credit` on the attachment right away, through `admin-ajax.php`, before the post is saved. Clean that meta up after testing on a shared site.
- On WordPress 7.1 the field sits under the block inspector's Settings tab, not the Content tab.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
