# ISMOS · Help Center

Public help docs for the ISMOS course platform (Moodle), served at **https://docs.ismos.xyz**. Static site, no login, independent of Moodle.

Built with [Astro](https://astro.build) + [Starlight](https://starlight.astro.build) and authored in [Markdoc](https://markdoc.dev) (`.mdoc`). Jira: ENG-453.

To edit or add guides, see **[CONTRIBUTING.md](CONTRIBUTING.md)**: it covers the whole flow from the GitHub website, with no install.

## Develop

```sh
npm install
npm run dev        # http://localhost:4321
npm run build      # static output in dist/
npm run preview
```

Node 22+ (see `.nvmrc`).

## Content layout

```
src/content/docs/
├── index.mdoc                 # Spanish landing (default locale, served at /)
├── access/                    # Spanish topics → /access/<slug>/
├── account/
├── teachers/
├── en/                        # English mirror → /en/...
│   ├── index.mdoc
│   ├── access/                # same file names as Spanish → /en/access/<slug>/
│   ├── account/
│   └── teachers/
└── pt/                        # Portuguese (pt-BR) mirror → /pt/...
```

Rules:

- **Spanish is the source of truth** (default locale). Every topic must exist in all three languages (Spanish, English, Portuguese); keep the **same file name** under `en/` and `pt/` so Starlight can pair them. If a translation is missing, Starlight shows the Spanish one with a notice.
- **Directory and file names are in English** in every locale, Spanish included, so the project structure and the URLs are the same everywhere. Only the content (titles, text, sidebar labels) is translated.
- URLs follow the file path in every locale (`/access/login-nostr/`, `/en/access/login-nostr/`, `/pt/access/login-nostr/`). Do **not** override `slug` in translated pages: Starlight pairs translations by path, and a custom slug breaks the pairing and produces duplicate fallback pages.
- Sidebar sections are auto-generated from the directories (`access`, `account`, `teachers`). Order pages with `sidebar: { order: N }` in the frontmatter. New sections: add a directory and register it in `astro.config.mjs` with its Spanish label and its English and Portuguese translations.
- The pages were first published under Spanish paths (`/acceso/...`, `/cuenta/...`, `/profesores/...`). `public/_redirects` sends those to the English paths with a 301; add a line there whenever you rename or move a page.
- Use Starlight components as Markdoc tags: `{% aside type="tip" %}`, `{% steps %}`, `{% tabs %}`, `{% linkcard /%}`, `{% cardgrid %}`. See https://starlight.astro.build/guides/authoring-content/#markdoc

## Adding a topic

1. Create `src/content/docs/<section>/<name>.mdoc` in Spanish with `title`, `description` and `sidebar.order`.
2. Create `src/content/docs/en/<section>/<name>.mdoc` in English and `src/content/docs/pt/<section>/<name>.mdoc` in Portuguese with the same fields (same file name, no `slug`).
3. Link between pages with absolute paths (`/access/login-nostr/`, `/en/access/login-nostr/`, `/pt/access/login-nostr/`).
4. `npm run build` must pass with no warnings.

## Look and feel

The site uses the ISMOS design system, the same one as [web](https://github.com/ismos-xyz/web):

- `src/styles/ismos/tokens.css` and `fonts.css` are copies of that repo's `src/styles/ismos/` (tokens keyed on Starlight's `data-theme` instead of `.dark`/`.light`). Fonts are self-hosted in `public/fonts/ismos/`. When the design system changes there, copy the files again.
- `src/styles/custom.css` maps the tokens onto Starlight's `--sl-*` variables and restyles the few Starlight components that disagree with ISMOS (no pills, no card shadows, radius 4).
- `src/components/ThemeProvider.astro` overrides Starlight's only to default to light when the device states no preference.

## Deploy

Netlify, from `netlify.toml` (`npm run build` → `dist/`). `docs.ismos.xyz` is a CNAME (Cloudflare DNS, proxy off) to the Netlify site.

## CI

`.github/workflows/gitleaks.yml` scans the whole git history for secrets (API keys, tokens, passwords) on every pull request and every push to `main`, and fails if it finds one. It runs the gitleaks binary pinned to a version and checked against its checksum (the official gitleaks-action needs a paid license on organization repos). To bump it, change `GITLEAKS_VERSION`. To run the same scan locally: `gitleaks git --redact .`

## TODO

- Open Graph / social preview image (the ISMOS lockup lives in the web repo's `public/media-kit/logos/`; needs a PNG for OG).
- Section `courses/` (enrolment, certificates) once the flows are confirmed with the team.
- Contact channel for the "escríbenos / contact us" mentions (support email or form).
