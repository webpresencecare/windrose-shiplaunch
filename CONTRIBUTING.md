# Contributing to Windrose Shiplaunch

Thank you for looking. Windrose Shiplaunch is part of [the Windrose Suite](https://www.webpresencecare.com/windrose/). The Suite is young, written with AI help, and I maintain it mostly alone: reviews from human developers are the most useful contribution right now.

## Ways to help

- **Review the code**: security, performance, accessibility, WordPress best practices, multisite edge cases. Open an issue describing what you found, with file and line.
- **Test on your setup**, especially what I do not test daily: Nginx, subdomain networks, mapped domains, large media libraries, many languages, right-to-left languages, object caches.
- **Report bugs**: what you did, what you expected, what happened, WordPress and PHP versions, other active plugins, and anything in `debug.log`.
- **Suggest features**: open an issue first. The Suite adds only what WordPress core lacks, so the first question is often "can core already do this?".

**Security issues are never reported in public issues.** See [SECURITY.md](SECURITY.md).

## Before a pull request

Please open an issue first, so we can agree on the approach. Then:

- Target WordPress 7.2+ and PHP 8.4+.
- WordPress core goes into the zip unmodified, and the plugins as their releases are: `bin/build-zip.sh` checks both against published checksums. A change to a plugin belongs in that plugin's repository.
- The installer drop-in (`wp-content/install.php`) only defines functions and hooks core's `wp_install` action: it replaces no core function, and it does nothing on the other admin screens that load the file. It has no namespace and no classes: every function starts with `windrose_shiplaunch_`, the one constant with `WINDROSE_SHIPLAUNCH_`.
- All user-facing strings translatable with the text domain `windrose-shiplaunch`, US English, `sprintf` with numbered placeholders and `/* translators: */` comments.
- The drop-in makes no request to another server, sends no telemetry and creates no table of its own (the network tables are WordPress's).
- Escape what the report prints. The lines written into `wp-config.php` and `.htaccess` are built from the address the drop-in has checked, and when a file cannot be written the report shows the lines to add by hand.
- Shell scripts start with `set -euo pipefail`.

## Checks

Every pull request must pass the repository's CI (`.github/workflows/ci.yml`). [README.md](README.md) says what it runs and how to run the same checks locally.

## AI-assisted contributions

My own work is written with Claude Code and says so in each commit (`Co-Authored-By`). If you use AI tools, please say so in your pull request too. Either way, you are responsible for having read, run and understood what you submit.

## License

By contributing, you agree that your contribution is licensed under GPL-2.0-or-later, like the rest of the project.
