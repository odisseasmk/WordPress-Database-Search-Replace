# WordPress Database Domain Search & Replace

A PHP tool for replacing domain names across a WordPress database during a site migration. It scans the database selected by `wp-config.php`, including tables outside the WordPress prefix.

## Start here

Use the command line for a migration when you have shell access. Back up the database, run a dry run, and check the reported changes before applying them. The browser interface is available for hosts where you can upload files. Remove it immediately after use.

## Features

- The scripts process PHP serialized values recursively and serialize them again after replacement.
- A bare domain replacement preserves each URL’s scheme. For example, `http://oldsite.com` becomes `http://newsite.com`. Bare matches can also occur in email addresses and longer strings.
- Dry runs report counts of changed column values per table. Check a database copy if you need to inspect individual replacements.
- **CLI or browser** — Use from command line or via web interface

## Requirements

- PHP 7.4 or higher with the `mysqli` extension
- MySQL/MariaDB database access
- A readable `wp-config.php` with quoted literal definitions for `DB_NAME`, `DB_USER`, `DB_PASSWORD` and the database host. The scripts parse the file as text.

## Installation

### Option A: Browser (upload folder)

1. Extract the repository locally. Edit `search-replace/config.php` and set a unique `SECRET_KEY`.
2. Upload only the `search-replace` folder directly under your WordPress root.
3. Visit `https://yoursite.com/search-replace/` in your browser
4. Enter the secret key to access the tool
5. **Delete the folder after use** for security

### Option B: Command line

1. If the script is in `search-replace/` directly under your WordPress root, run `php wp-domain-replace.php` from that folder.
2. If the script is in the WordPress root or any other location, pass `--wp-path=/path/to/wordpress` explicitly. The automatic lookup checks the parent and grandparent of the script’s directory.

## Usage

### Option 1: Command-line arguments

```bash
php wp-domain-replace.php --old=oldsite.com --new=newsite.com
```

### Option 2: Interactive mode (prompts for input)

```bash
php wp-domain-replace.php
```

If either domain is missing, the CLI prompts for both and asks whether to run a preview. Answer `y` for a dry run even if you supplied `--dry-run`. Pressing Enter at that prompt selects live mode.

### Option 3: Dry run (preview without changes)

```bash
php wp-domain-replace.php --old=staging.example.com --new=example.com --dry-run
```

### Option 4: Specify WordPress path

```bash
php wp-domain-replace.php --wp-path=/path/to/wordpress --old=localhost --new=example.com
```

### All options

| Option | Description |
|--------|-------------|
| `--old=DOMAIN` | Domain to find (e.g., `oldsite.com` or `localhost/wp`) |
| `--new=DOMAIN` | Domain to replace with |
| `--dry-run` | Report counts without modifying the database |
| `--wp-path=PATH` | Path to WordPress root (automatic lookup checks the script directory’s parent and grandparent) |
| `--skip-tables=` | Comma-separated list of tables to skip |
| `--help` | Show usage help |

## Before you run

1. **Backup your database** — Always create a full backup before running
2. **Test with dry run** — Use `--dry-run` first to see what will change
3. **Update wp-config.php** — After changing domains, update `WP_HOME` and `WP_SITEURL` in wp-config if you use them

## What gets updated

The script examines supported text and blob columns across the selected database. When a table lacks a primary key, matching duplicate rows can be ambiguous. Use the CLI’s `--skip-tables` option to exclude tables you intend to handle separately. Common targets include the following.

- `wp_options` — `siteurl`, `home`, and other option values
- `wp_posts` — Post content, excerpts, GUIDs
- `wp_postmeta` — Serialized meta data (widgets, theme settings, etc.)
- `wp_comments` — Comment content and author URLs
- Plus any custom tables from plugins

## Example workflow (browser)

1. Backup your database
2. Set `SECRET_KEY` in `config.php` locally.
3. Upload the configured folder to `yoursite.com/search-replace/`.
4. Visit the URL, enter your key
5. Enter old/new domains, keep "Dry run" checked, click Run
6. Review the preview, then uncheck "Dry run" and run again to apply
7. Delete the folder when done

## Example workflow (CLI)

```bash
# From the search-replace folder (inside your WordPress root or with --wp-path):
# 1. Backup your database first!
# 2. Run a dry run to preview
php wp-domain-replace.php --old=staging.mysite.com --new=mysite.com --dry-run

# 3. If output looks correct, run for real
php wp-domain-replace.php --old=staging.mysite.com --new=mysite.com
```

## Security

- **Browser:** Set a strong `SECRET_KEY` in `config.php` and delete the folder after use
- **CLI:** Run from command line only; delete or move the script after use on production
- Uses your existing `wp-config.php` credentials (no additional config needed)

## License

[GNU General Public License v3.0](LICENSE).
