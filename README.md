# Shuja Sajid — Academic Website

Personal academic website of **Shuja Sajid**, Research Scholar in the Department of Computer Science at [Jamia Millia Islamia](https://www.jmi.ac.in/), New Delhi.

🌐 Live: <https://shujasajid.github.io>

Built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll starter (v1.x).

## Run locally

Requires [Docker](https://docs.docker.com/get-docker/) and Docker Compose.

```bash
docker compose pull
docker compose up
```

Open <http://localhost:8080>. Page edits reload automatically; restart the container after `_config.yml` edits:

```bash
docker compose restart
```

## Content map

- About page and profile photo: `_pages/about.md`, `assets/img/prof_pic.jpg`
- CV (page render and auto-generated PDF): `_data/cv.yml`, design in `assets/rendercv/`
- Publications: `_bibliography/papers.bib`
- GitHub repositories page: `_data/repositories.yml`
- Social links: `_data/socials.yml`
- Site settings (name, URL, feature flags): `_config.yml`

## Deployment and CI

On a push to `main`:

- **Deploy site** (`.github/workflows/deploy.yml`) — builds the Jekyll site, purges unused CSS, and publishes `_site` to the `gh-pages` branch when site content, config, or assets change (or after **Render a CV** completes).
- **Check for broken links on site** — runs after a successful deploy and checks local links in the deployed `gh-pages` output.
- **Render a CV** — runs when `_data/cv.yml` or `assets/rendercv/` changes, regenerating the PDF in `assets/rendercv/rendercv_output/` and committing it back before triggering a deploy.
- **Prettier code formatter** — checks formatting on code/content changes.
- **Upgrade contract checks** — runs when `_config.yml`, `Gemfile`, `Gemfile.lock`, or `.al-folio-overrides.yml` changes (or manually).

Manual-only workflows: **Axe accessibility testing** (checks the deployed `gh-pages` site) and **Lighthouse Badger** (requires the `LIGHTHOUSE_BADGER_TOKEN` secret).

## Notes

- The navbar menu centering is an intentional site-owned style override ([`assets/css/main.scss`](assets/css/main.scss) + [`_sass/_navbar-center.scss`](_sass/_navbar-center.scss)), tracked in `.al-folio-overrides.yml`. Because `npm run lint:style-contract` enforces the upstream thin-starter rule against `_sass/`, it is expected to report that override on this personal site.
- Upstream template docs live in `docs/` and are excluded from the built site.

## Credits

Based on [al-folio](https://github.com/alshedivat/al-folio) (MIT License). See [LICENSE](LICENSE).
