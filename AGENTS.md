# Agent Guidelines — Shuja Sajid Personal Site

This repository hosts the personal academic website of **Shuja Sajid** (<https://shujasajid.github.io>), built on [al-folio](https://github.com/alshedivat/al-folio) v1.x (`theme: al_folio_core`).

## Repository layout

- `_config.yml` — site identity, SEO/Open Graph/Schema.org metadata, feature flags, exclusions, and Jekyll plugin configuration.
- `_pages/` — site pages (`about.md`, `publications.md`, `repositories.md`, `cv.md`, `teaching.md`, `404.md`).
- `_data/` — structured site data (`cv.yml` for RenderCV + `/cv/`, `socials.yml`, `repositories.yml`, `coauthors.yml`, `venues.yml`).
- `_bibliography/papers.bib` — BibTeX entries rendered by `jekyll-scholar`.
- `assets/rendercv/` — RenderCV config (`design.yaml`, `locale.yaml`, `settings.yaml`) and generated PDF output (`assets/rendercv/rendercv_output/`).
- `assets/teaching/` — downloadable course assignment templates.
- `assets/img/` — site images (`prof_pic.jpg` is currently a placeholder until replaced).
- `assets/css/main.scss` & `_sass/_navbar-center.scss` — **intentional local style override** centering the desktop navbar menu, tracked in `.al-folio-overrides.yml`.

## Important rules & gotchas

1. **Root user site (`baseurl` is empty).** Published at `https://shujasajid.github.io/`, NOT `/al-folio/`. Never pass `--baseurl /al-folio` for production builds.
2. **Features are gated in `_config.yml`.** Unused heavy features (`enable_math`, `enable_masonry`, `enable_medium_zoom`, `enable_progressbar`, `back_to_top`, `enable_publication_badges`) are intentionally `false`. Keep `al_folio.*` contract keys intact for `bundle exec al-folio upgrade audit`.
3. **`Gemfile` and `_config.yml` `plugins:` must agree.** Adding or removing a plugin requires updating both.
4. **Local style override:** `npm run lint:style-contract` enforces the upstream starter's rule against `_sass/` and will report `_sass/_navbar-center.scss` here; that failure is expected for this personalized site. After updating `al_folio_core`, run `bundle exec al-folio upgrade overrides audit` to check for drift.

## Local checks & dev server

```bash
npm run lint:prettier          # required formatting check (Prettier + Liquid plugin)
npx prettier . --write         # auto-format modified files
docker compose up -d           # local preview at http://localhost:8080 (if Docker is installed)
```

## CI workflows (`.github/workflows/`)

- `deploy.yml` — builds with Jekyll (`JEKYLL_ENV=production`), runs PurgeCSS, and deploys `_site` to `gh-pages` when site inputs change or after **Render a CV** finishes.
- `render-cv.yml` — renders `Shuja_Sajid_CV.pdf` when `_data/cv.yml` or `assets/rendercv/*.yaml` changes and commits it back, triggering `deploy.yml`.
- `broken-links-site.yml` — runs `lychee` offline against `gh-pages` after every successful deploy.
- `prettier.yml` — runs Prettier check on code/content pushes and PRs.
- `upgrade-check.yml` — runs `bundle exec al-folio upgrade audit` when `_config.yml`, `Gemfile`, `Gemfile.lock`, or `.al-folio-overrides.yml` changes.
- `axe.yml` & `lighthouse-badger.yml` — manual (`workflow_dispatch`) accessibility and Lighthouse audits against the deployed site.
