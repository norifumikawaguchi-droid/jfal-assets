# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A static asset repository holding images used in JFAL emails. There is no application code, build system, linter, or test suite — the repository is just PNG files at the root plus this documentation.

Because these images are referenced by URL from email templates (e.g. via raw GitHub URLs), treat every existing file as live in production:

- **Never rename, move, or delete an existing image** — that would break the emails that embed it. Add a new file instead.
- To "update" an image that must keep its URL, overwrite the file in place with the same filename.

## Conventions

- **Filenames**: lowercase snake_case, `.png` format.
  - People photos: `photo_<lastname>_<variant>.png`, where `<variant>` is `sm` (small portrait, 200px wide) or `sq` (200×200 square).
  - Other assets are named by purpose, e.g. `logo_email.png`.
- **Commit messages**: short and descriptive of the asset added, matching existing history (e.g. `add photo_yoshida_sm`).
- Keep images reasonably small (existing files are all under ~100 KB) since they are loaded in email clients.
