# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

Jekyll 3.9 (via the `github-pages` gem), theme `remote_theme: mmistakes/minimal-mistakes@4.24.0`, kramdown for markdown. No JS build step, no package.json.

## Commands

- Install: `bundle install`
- Dev serve (localhost:4000): `bundle exec jekyll serve --config _config.yml,_config_dev.yml`
- Prod build: `bundle exec jekyll build --config _config.yml,_config_prod.yml`

No test suite, no linter, no CI. A successful `jekyll build` is the only available verification.

## Posts

- Published: `_posts/YYYY-MM-DD-slug.md`
- Drafts: `_drafts/`
- Front matter: `layout: single, title, date, categories, comments, lang: en, tags, image`

## Gotchas

- Config is three-tier: `_config.yml` (base) plus `_config_dev.yml` or `_config_prod.yml` (env overrides — different `url`, analytics, comments provider). Always pass both files via `--config`; editing one in isolation breaks the other environment.
