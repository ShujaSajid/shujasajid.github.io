# CLAUDE.md

Guidance for Claude Code working in this repository.

@AGENTS.md

`AGENTS.md` (imported above) is the authoritative entry point for this personal site repository (`https://shujasajid.github.io`). Upstream template documentation remains in [`docs/`](docs/README.md) for reference and is excluded from the built site.

## Operational notes

- **Formatting:** Run `npm run lint:prettier` before committing (`npx prettier . --write` fixes formatting).
- **CV updates:** Edit `_data/cv.yml` (keep RenderCV dates lowercase, e.g. `present`). Pushing to `main` triggers `render-cv.yml`, which commits the updated PDF and triggers `deploy.yml`.
- **Gem upgrades:** If updating `Gemfile` pins, run `bundle exec al-folio upgrade audit` and `bundle exec al-folio upgrade overrides audit` (or verify via `upgrade-check.yml` in CI).
- **Docker dev loop:** `docker compose up -d` serves at `http://localhost:8080` from container-local `/tmp/_site` and restarts automatically on `_config.yml` edits.
