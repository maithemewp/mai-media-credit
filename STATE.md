# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.2.3 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass, unreleased:

- @wordpress/scripts 37, `build/` rebuilt. `editor.js` and the CSS came out byte-identical; only `editor.asset.php` changed format.
- PHPStan at level 5 with a day-one baseline (1 error).
- `config.platform.php` pinned to `Requires PHP` 8.2.
- Fleet `.distignore` and `.gitattributes` (source: mai-accordion), `mai-sites.json` gitignored.

## Next

- Patch release with this pass, when Mike approves it.

## Blocked / waiting on

- 10 dev-only npm advisories come pinned inside @wordpress/scripts 37.3.0 (markdownlint-cli, npm-packlist). No fix short of a wp-scripts release. `npm audit --omit=dev` is clean.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-media-credit` prints only the plugin name, apart from the npm advisories above.
- `composer install && composer stan` reports no errors.
- No automated tests. By hand: insert an Image block, open the block sidebar's Settings tab, type a Media Credit, save and reload (no invalid-block warning). The front end shows `<span class="media-credit">Credit: ...</span>` inside the figure.

## Gotchas

- Typing in the Media Credit field writes `_media_credit` on the attachment right away, through `admin-ajax.php`, before the post is saved. Clean that meta up after testing on a shared site.
- On WordPress 7.1 the field sits under the block inspector's Settings tab, not the Content tab.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
