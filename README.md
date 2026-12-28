# Windrose Shiplaunch

> Part of **[the Windrose Suite](https://www.webpresencecare.com/windrose/)**: WordPress for networks of sites, private by default, multilingual if you want it, free for everyone. Each Windrose plugin and theme works on its own.

The distribution zip of **the Windrose Suite** and its installer: WordPress core, unmodified, plus the Windrose plugins and a drop-in that turns the new installation into a network of sites. After logging in, Windrose Helm's **Set up** screen offers the remaining choices (addresses, languages, plugins, privacy).

Requires PHP 8.4 and WordPress 7.2. The zip carries the newest WordPress release of the day it is built.

User documentation: [docs/install.md](docs/install.md) (new installations), [docs/existing-networks.md](docs/existing-networks.md) (the plugins on a network that already exists).

## What the zip holds

`windrose-suite.zip`, root folder `windrose/`:

| Part | Source | Checked |
|---|---|---|
| WordPress core | The official zip from wordpress.org (the newest release, `CORE=<version>`, or `CORE=nightly`) | Every file against the md5 checksums wordpress.org publishes for that version; no file outside `wp-content/` may be missing or extra |
| Windrose Helm, Windrose Anchors, Windrose Sabir (`wp-content/plugins/`) | The latest GitHub release of each (`<slug>.zip`) | sha256 against the digest GitHub publishes for the asset; one `<slug>/` root folder |
| `wp-content/install.php` | This repository | |

Core's own bundled themes and plugins stay as shipped (Windrose Helm hides classic themes). Multisite Language Switcher is not in the zip: the Set up screen installs it from wordpress.org when the network is multilingual. `windrose-suite.txt` next to the zip lists the versions inside.

## The installer drop-in

WordPress loads `wp-content/install.php` from `wp-admin/includes/upgrade.php`, which about ten admin files include, so the drop-in only defines functions and hooks core's `wp_install` action (fired once, at the end of core's installation: the installer screens and `wp core install`). It replaces no core function. In that action:

1. Refuses addresses with a port other than 80 or 443, or without a usable host name (the site then stays a single site, and the "Success!" page says why).
2. Sets the multisite table names on `$wpdb`, `install_network()`, `populate_network()` (subdirectories; the administrator becomes super admin).
3. Writes the installer's language as the network language, network-activates Windrose Helm and stores `windrose_helm_setup` (status `pending`), directly in the network meta table (the site is not a network yet in that request).
4. Writes the six multisite constants into `wp-config.php` above "That's all, stop editing!" (or above the `wp-settings.php` line); never when a network constant is already there.
5. Writes the subdirectory rules into `.htaccess` (Apache, and WP-CLI where the server is unknown); Nginx and IIS get the rules to add by hand.
6. Deletes itself. From then on the network behaves like vanilla WordPress.
7. Reports on the "Success!" page (or WP-CLI's output), with the lines to add by hand when a file could not be written.

Not done by the drop-in: subdomains (Windrose Helm's Set up screen switches while the network has one site), languages beyond the installer's, plugins, privacy choices.

## Building

```
bin/build-zip.sh [vX.Y.Z]          # dist/windrose-suite.zip and dist/windrose-suite.txt
CORE=7.2 bin/build-zip.sh          # a given WordPress version instead of the newest release
CORE=nightly bin/build-zip.sh      # the nightly build (the next WordPress version), for tests only
PLUGINS=local bin/build-zip.sh     # the working copies in ../windrose-<name> instead of their releases (tests)
```

The plugin repositories are public: no token is needed. `GH_TOKEN` (optional) only raises GitHub's limit for anonymous API calls.

## Checks

Locally (`composer install` brings PHPCS and PHPStan): `vendor/bin/phpcs`, `vendor/bin/phpstan analyse -c phpstan.neon.dist`, PHPUnit on a test database (`bin/install-wp-tests.sh <folder>`, then `WP_TESTS_DIR=<folder>/develop/tests/phpunit WP_TESTS_CONFIG_FILE_PATH=<folder>/wp-tests-config.php vendor/bin/phpunit`), and the WP-CLI install test `tests/install/cli-install.sh <zip> <folder> <url>` on an empty database.

**Browser tests.** The Playwright tests in `tests/e2e/` are not run on GitHub, and nothing in this repository installs or configures Playwright. To run them you need `@playwright/test` and `@axe-core/playwright` installed yourself, where Node finds them from that folder (from the repository's folder, `npm install --prefix tests/e2e --no-save @playwright/test @axe-core/playwright` puts them in `tests/e2e/node_modules`, which git ignores) and one of Playwright's browsers; a Playwright configuration of your own (`testDir` this folder, one worker, certificate errors ignored when the server's certificate is self-signed, and a test timeout of several minutes: the tests give the Set up screen up to four); and WP-CLI (`wp`) on the same machine, working in the folders of the installations below and allowed to change their files. No `baseURL` and no stored login are needed: the tests build every address from the host, always with `https://`, and log in themselves as `owner`, with the fixed password written at the top of each spec file. They read four environment variables: `WINDROSE_E2E_HOST` (the web server's host, default `localhost`), `WINDROSE_E2E_INSTALL_PATH` (the folder served at `/shiplaunch-e2e/` of the host), `WINDROSE_E2E_EXISTING_PATH` (the folder served at `/existing-e2e/`) and `WINDROSE_E2E_ZIPS` (a folder holding `windrose-helm.zip`, `windrose-anchors.zip` and `windrose-sabir.zip`, which the tests upload as a person would). The three folders have no default: a test stops with a message when the one it needs is not set.

Each spec file needs a throwaway installation that you make before the run, never a site in use: on Apache with PHP 8.4 or newer, where WordPress may write `wp-config.php`, `.htaccess` and `wp-content`, and on a server that can reach wordpress.org (language packs, Multisite Language Switcher). The tests make none of it and put nothing back: a spec file changes its installation for good, so run one spec file at a time, then delete the folder and the database and make them again for the next one.

- **`install.spec.mjs`** (a new installation from the zip). At `/shiplaunch-e2e/`: the contents of the `windrose` folder of `windrose-suite.zip` and a `wp-config.php` for an empty database; WordPress not installed yet. The test runs the installer in French with the administrator `owner`, then Set up keeping French for the main site and adding German (Switzerland), Italian and Esperanto, network media on, privacy on; then it checks the four sites, their languages, titles ("Windrose e2e - DE") and default content (each first post in its own language, in blocks), Multisite Language Switcher without flags, the plugins, the language group, the hreflang links and `lang` attribute of each home page, the missing emoji script, and that the Set up screen and core's installer are closed.
- **`existing-network.spec.mjs`** (the plugins added to a network, [docs/existing-networks.md](docs/existing-networks.md)). At `/existing-e2e/`: a subdirectory network in English whose network administrator is `owner`, with no Windrose plugin and no other plugin active for the network than Multisite Language Switcher (from wordpress.org, 3.2.0 or later, its "hreflang x-default" setting on automatic); a site `/fr/` in French (`fr_FR`) and a site `/social/` in English; the classic theme Twenty Twenty-One on `/social/`, a block theme on the two others; Multisite Language Switcher's settings saved on the three sites; on the main site a published post with the address `welcome` and one image, the only item of its media library; on `/fr/` a published post `bienvenue`; the two posts linked as translations of each other. The test uploads the three plugins in Network Admin and activates them for the network; nothing may change until the owner chooses (pages, links, media, no Set up screen, the block-only defaults off and Site Health reporting the classic theme); then a language group of English and French and the image shared with `/fr/` work.
- **`existing-single.spec.mjs`** and **`existing-single-helm.spec.mjs`** (a single site that becomes a network; a new installation for each). At `/existing-e2e/`: a newly installed single site in English on a block theme, administrator `owner`, no plugin active, WordPress's first post left as it is, permalinks `/%postname%/` with their rules in `.htaccess`, a published post with the address `welcome-to-our-site`, dated more than a month ago, whose text has "Our first article.", and a published page `about`; `wp-config.php` in the installation's folder, with its line `/* That's all, stop editing! */`. The first converts the site with WordPress's own Network Setup: it writes the lines core shows into `wp-config.php` and `.htaccess` itself (the person running the tests must be allowed to), and waits 2.5 seconds after each change, so PHP's opcode cache must look for changed files at least every 2 seconds (PHP's default); it checks core's two rules, the changed post addresses and their redirects, that the plugins change nothing until chosen, then a French site in a language group. The second uploads Windrose Helm and uses Tools, Make a network: one click, the copies of the two files (Apache must refuse to serve `.htaccess.backup`, as it does by default), the old post address redirected to `/blog/<post>/`, then a German site added by Set up.

**On GitHub** (`.github/workflows/ci.yml`): `php -l` on PHP 8.4, 8.5 and 8.6, PHPCS, PHPStan (PHP 8.4), `bash -n`, PHPUnit (single site) on the newest WordPress release and the nightly with PHP 8.4, 8.5 and 8.6, and the zip built from the latest releases and installed with WP-CLI (`tests/install/cli-install.sh`) on PHP 8.4, 8.5 and 8.6.

## Releasing

1. Release the plugins first (the zip takes their latest releases).
2. Set the version in `wp-content/install.php` (the `Version:` line and `WINDROSE_SHIPLAUNCH_VERSION`) and in `tests/phpunit/InstallerTest.php`, which expects the same number; run the checks, commit, wait for the green CI run.
3. Tag `vX.Y.Z` and push the tag: `.github/workflows/release.yml` builds the zip (refusing a tag that does not match the version) and publishes it with the list of what is inside.

## Status

Download `windrose-suite.zip` from this repository's GitHub releases. The Suite is not on wordpress.org.

## Security

Please report vulnerabilities privately, never in a public issue: see [SECURITY.md](SECURITY.md).

## Contributing

Reviews, tests and issues are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## How this code is written

I write this distribution with Claude Code (Anthropic's AI coding assistant): I design each feature, test it on real sites and review every release. Commits written with Claude say so in a `Co-Authored-By` line. Human review is especially welcome.

## License

GPL-2.0-or-later.
