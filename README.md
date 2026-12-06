[![Laravel Scout Bulk Actions](https://raw.githubusercontent.com/mozex/laravel-scout-bulk-actions/main/art/banner.png)](https://mozex.dev/docs/laravel-scout-bulk-actions)

# Laravel Scout Bulk Actions

[![Latest Version on Packagist](https://img.shields.io/packagist/v/mozex/laravel-scout-bulk-actions.svg?style=flat-square)](https://packagist.org/packages/mozex/laravel-scout-bulk-actions)
[![GitHub Checks Workflow Status](https://img.shields.io/github/actions/workflow/status/mozex/laravel-scout-bulk-actions/checks.yml?branch=main&label=checks&style=flat-square)](https://github.com/mozex/laravel-scout-bulk-actions/actions/workflows/checks.yml)
[![Docs](https://img.shields.io/badge/docs-mozex.dev-10B981?style=flat-square)](https://mozex.dev/docs/laravel-scout-bulk-actions/v1)
[![License](https://img.shields.io/github/license/mozex/laravel-scout-bulk-actions.svg?style=flat-square)](https://packagist.org/packages/mozex/laravel-scout-bulk-actions)
[![Total Downloads](https://img.shields.io/packagist/dt/mozex/laravel-scout-bulk-actions.svg?style=flat-square)](https://packagist.org/packages/mozex/laravel-scout-bulk-actions)

Laravel Scout's built-in commands work on one model at a time. If your project has ten searchable models, that's ten separate `scout:import` calls every time you need to rebuild your indexes. This package fixes that.

Scout Bulk Actions auto-discovers every model that uses the `Searchable` trait and lets you import, flush, or refresh all of them with a single command. It also supports queued bulk imports for projects where synchronous indexing is too slow.

> **[Read the full documentation at mozex.dev](https://mozex.dev/docs/laravel-scout-bulk-actions/v1)**: searchable docs, version requirements, detailed changelog, and more.

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Commands](#commands)
  - [scout:import-all](#scoutimport-all)
  - [scout:flush-all](#scoutflush-all)
  - [scout:queue-import-all](#scoutqueue-import-all)
  - [scout:refresh](#scoutrefresh)
  - [Production Safety](#production-safety)
- [How It Works](#how-it-works)

## Support This Project

I maintain this package along with [several other open-source PHP packages](https://mozex.dev/docs) used by thousands of developers every day.

If my packages save you time or help your business, consider supporting my work. Your support lets me keep these packages updated, respond to issues quickly, and ship new features.

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_on_GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/mozex) [![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mozex)

Business sponsors get logo placement in package READMEs. [**See sponsorship tiers →**](https://github.com/sponsors/mozex)

## Installation

> **Requires [PHP 8.2+](https://php.net/releases/)** - see [all version requirements](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/requirements)

Install the package via Composer:

```bash
composer require mozex/laravel-scout-bulk-actions
```

That's it. The package auto-registers its service provider via Laravel's package discovery.

## Configuration

Run the install command:

```bash
php artisan scout-bulk-actions:install
```

It publishes `config/scout-bulk-actions.php`:

```php
return [
    'model_directories' => [
        app_path('Models'),
        // base_path('Modules/*/Models'),
    ],
];
```

The `model_directories` array tells the package where to look for your searchable models. By default it scans `app/Models`, which covers most Laravel projects.

Glob patterns work here too. If you're using a modular architecture, something like `base_path('Modules/*/Models')` will scan the `Models` directory inside every module at once.

After changing the config in production, run `php artisan config:clear` to pick up the new values.

## Commands

### `scout:import-all`

Imports all discovered searchable models into the search index:

```bash
php artisan scout:import-all
```

You can control the chunk size (how many records are sent per batch) with the `--chunk` option:

```bash
php artisan scout:import-all --chunk=200
```

If omitted, it falls back to the `scout.chunk.searchable` config value.

Pass `--fresh` to flush each model from the index right before that model is imported:

```bash
php artisan scout:import-all --fresh
```

This isn't the same as `scout:refresh`, which empties every index first and only then starts importing. With `--fresh`, a model is missing from the index for the length of its own import and no longer, so the rest of your search keeps working while the rebuild runs.

### `scout:flush-all`

Removes all records from the search index for every discovered model:

```bash
php artisan scout:flush-all
```

### `scout:queue-import-all`

For large datasets, synchronous imports can be slow. This command dispatches queued jobs that split each model's records into chunks by ID range, the same approach Scout's native `scout:queue-import` uses, but applied across all your models at once:

```bash
php artisan scout:queue-import-all
```

Options:

```bash
# Set the chunk size per job
php artisan scout:queue-import-all --chunk=500

# Specify which queue to dispatch jobs to
php artisan scout:queue-import-all --queue=indexing

# Queue the highest IDs first
php artisan scout:queue-import-all --order=desc
```

By default the jobs are queued from the lowest ID upward, which means your oldest rows get indexed first. `--order=desc` flips that. On a rebuild that takes hours, this puts recent content back into search early instead of last. The value has to be `asc` or `desc`, and the option requires Laravel Scout 11.4 or newer.

This is the fastest way to rebuild indexes for projects with many models and millions of rows.

### `scout:refresh`

Flushes then imports, in one step. Useful when you need a clean re-index:

```bash
php artisan scout:refresh
```

You can also target a single model:

```bash
php artisan scout:refresh "App\Models\Post"
```

When no model is specified, it runs `scout:flush-all` followed by `scout:import-all` under the hood. The `--chunk` option works here too.

### Production Safety

All commands ask for confirmation when `APP_ENV` is `production`. To skip the prompt (for CI pipelines or automated scripts), pass `--force`:

```bash
php artisan scout:import-all --force
php artisan scout:flush-all --force
php artisan scout:queue-import-all --force
php artisan scout:refresh --force
```

## How It Works

The package scans the directories you've configured using Symfony's Finder component. For each PHP file it finds, it:

1. Converts the file path to a fully qualified class name.
2. Checks via Reflection that the class is a concrete (non-abstract) Eloquent model.
3. Verifies the class uses Laravel Scout's `Searchable` trait.

Models that pass all three checks are collected, and the chosen Scout command (`scout:import`, `scout:flush`, or `scout:queue-import`) runs against each one. A progress bar tracks the operation so you can see where things stand.

If any single model fails during the operation, the command stops immediately and returns a failure exit code.

## Resources

Visit the [documentation site](https://mozex.dev/docs/laravel-scout-bulk-actions/v1) for searchable docs auto-updated from this repository.

- **[AI Integration](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/ai-integration)**: Use this package with AI coding assistants via Context7 and Laravel Boost
- **[Requirements](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/requirements)**: PHP, Laravel, and dependency versions
- **[Changelog](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/changelog)**: Release history with linked pull requests and diffs
- **[Contributing](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/contributing)**: Development setup, code quality, and PR guidelines
- **[Questions & Issues](https://mozex.dev/docs/laravel-scout-bulk-actions/v1/questions-and-issues)**: Bug reports, feature requests, and help
- **[Security](mailto:hello@mozex.dev)**: Report vulnerabilities directly via email

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
