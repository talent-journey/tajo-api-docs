# AI Agent Instructions for the Tajo API Docs

This repo holds the public documentation of Tajo's REST API: `openapi.yaml` (OpenAPI 3.1) rendered by Scalar in `index.html`. GitHub Pages deploys it from `main` (`.github/workflows/deploy.yml`), so whatever is pushed to `main` is public right away.

## Editing the spec

- The API lives in the Tajo app (`../tajo`, `app/controllers/api/`). Whenever its endpoints, fields, rights or webhook events change, update `openapi.yaml` in the same change.
- The server URL is `https://tajo.pro/api/v1`, so paths are written without `/api/v1`.
- Keep `npx @redocly/cli lint openapi.yaml` at 0 errors.
- Write in English only, also for names of rights, menus and buttons in Tajo ("the right to view and edit assets", "Settings › Integrations"), and for Tajo terms: a Sparte is a sub company group. German stays only where the API itself returns it, such as validation messages or values people entered.
- Push `main` together with the Tajo deploy that ships the documented behaviour, not before, so the docs never describe endpoints that aren't live.

## Versions and tags

- Raise `info.version` in `openapi.yaml` once per release (semantic versioning: patch for fixes and wording, minor for new endpoints, fields or events, major for breaking changes). Several commits may belong to one version.
- **Tag every released version in git** with an annotated tag named after it, e.g. `v1.4.0`, on the commit that goes live: the head of `main` when it is pushed for that release.
  ```bash
  git tag -a v1.4.0 -m "API docs 1.4.0: writing through the API, access rights per key and webhooks"
  git push origin main --follow-tags
  ```
- The tag message says in one line what the version added. Never move or reuse a tag; a correction is a new patch version.
