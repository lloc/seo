# CLAUDE.md

Guidance for coding agents in this repository.

## About

`lloc/seo` is a small Composer library for SEO in WordPress themes and plugins. Callers provide title, description and share image through filters; the library decides where they go. Without an SEO plugin it sets `<title>` and prints `og:title`, `meta description`, `og:description` and `og:image`. With an SEO plugin active it prints nothing and hands the values to the plugin where the plugin has none, keeping values an editor set. A helper removes default WordPress `<head>` tags most sites do not need. Code lives in `src/Helper`, `src/Meta` and `src/Utils` (namespace `lloc\SEO\`).

## Commands

```bash
composer install
composer qa                 # phpcs + phpstan + phpunit
composer phpunit            # tests; composer phpunit:coverage for HTML coverage (Xdebug)
composer phpcs              # coding standards; composer phpcs:fix to auto-fix
composer phpstan
```

## Conventions

- PHP **8.1+**. This is a library: no direct output on include, no global side effects; everything is opt-in via hooks and filters.
- Support for each SEO plugin is an adapter; adding a new plugin must not change behaviour for the others.
- Public filter names are API. Do not rename them without a deprecation path.
- Branch: `main`. Used by the Ploetner plugins via Composer.

## Ploetner family context

One base block theme (`ploetner-theme`) with a style variation per brand, plus one plugin per brand for its chrome and content (`ploetner-dev-blocks`, `ploetner-cloud-blocks`). Shared pieces: `ploetner-site-txt` (llms.txt, security.txt) and the `lloc/seo` library. Sites run as a WordPress multisite (ploetner.dev, ploetner.cloud, msls.co); the language switcher blocks rely on the Multisite Language Switcher.

Vault notes: `~/Claude/Projects/Code/seo.md` (status, decisions) and `~/Claude/Code.md` (all repos). After significant changes add a dated line to the vault note.
