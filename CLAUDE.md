# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal software-engineering blog. Pushing to `master` publishes the live site through GitHub Pages.

Almost all day-to-day work is **authoring Markdown posts**, not editing code.

## Local development

`_config.yml` is **not** reloaded by `jekyll serve` — restart the server after changing it.

## Authoring content

- A post's URL comes from its filename slug, not its front matter `title` or date: `_posts/2024-11-18-hosting-backend-apis.md` is served at `/hosting-backend-apis/`. Renaming a published post breaks its link.
- Front matter is just `title` and (optionally) `tags`. Everything else comes from `defaults:` in `_config.yml`, so don't repeat it in posts.

## Writing

- Write all output in English unless the user asks for another language.
- Prose, your reply included → **unslop-fork**. Docs, PR descriptions, commit messages → **technical-writing-fork**.

## Architecture notes

- **Theme is remote + vendored.** `_layouts/`, `_includes/`, `_sass/`, and `assets/js|css` are local copies of the Minimal Mistakes theme and override `remote_theme`. Most are unmodified upstream files — prefer changing `_config.yml`, `_data/`, or `assets/` overrides over editing them.
