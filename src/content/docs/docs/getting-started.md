---
title: Getting Started
description: Install, run the dev server, point the loader at real content, and produce your first build.
---

These docs describe Subfolio-Astro **1.0.0** ([release notes](/subfolio-astro-docs/docs/releases/v1-0-0/)).

## Install

```sh
git clone https://github.com/ryanilano/subfolio-astro.git
cd subfolio-astro
npm install      # Node 24 (see .nvmrc)
```

To build exactly the released version, check out the tag first: `git checkout v1.0.0`.

## Run

```sh
npm run dev      # astro dev → browse the rendered listing/detail pages
```

## Point it at your content

The loader reads `SUBFOLIO_CONTENT_DIR`, defaulting to the bundled `content/examples/`
fixture so the repo runs standalone. Point it at a live Subfolio install's `directory/`
to run against real content.

Set it in `.env.content` (gitignored):

```sh
SUBFOLIO_CONTENT_DIR=/path/to/subfolio/directory
```

Then run through `./dev-content.sh` instead of `npm` directly. Astro only loads
dotenv values at render time — not at config time when the loader resolves the
content directory, and the `gen-*` scripts read no dotfile at all — so the wrapper
promotes `SUBFOLIO_CONTENT_DIR` from `.env.content` to a real exported shell var
before either build phase runs:

```sh
./dev-content.sh          # npm run dev
./dev-content.sh build    # npm run build
./dev-content.sh preview  # npm run preview
```

Plain `npm run dev` still works — it just falls back to `content/examples/`.

## First build

```sh
npm run build    # astro check (types) + astro build
npm run preview  # serve the static build locally
npm test         # smoke and unit tests
npm run deploy   # build, then publish to Cloudflare Pages (wrangler pages deploy)
```

Every convention in the [Conventions reference](/subfolio-astro-docs/docs/conventions/)
is exercised by the bundled fixture, so a plain `npm run build` is enough to see
everything render — no live content needed to get started.

## Build settings

These build settings are environment variables, read when the build runs. All are
optional; unset values give the bundled demo. Site-wide options (site name, logo,
listing defaults) stay in `config/settings.yml`.

| Variable | Default | What it does |
|---|---|---|
| `SUBFOLIO_CONTENT_DIR` | `content/examples/` | The content folder to publish. |
| `SUBFOLIO_CONFIG_DIR` | `config/` | Where `settings.yml`, `filekinds.yml` and themes are read from. |
| `SUBFOLIO_TEXT_RENDERING` | `markdown` | How text embeds and `.txt` pages render: `markdown`, `textile` or `none`. Any other value stops the build. See [Text rendering](/subfolio-astro-docs/docs/conventions/embeds/#text-rendering). |
| `SUBFOLIO_THEME` | `theme` in `settings.yml`, then `default` | The theme folder under `config/themes/`. |
| `SUBFOLIO_SITE_URL` | `https://subfolio-astro.ilano.fyi` | The site URL used for canonical and Open Graph links. |
| `SUBFOLIO_BASE_PATH` | `/` | The path the site is served under, with leading and trailing slash (the GitHub Pages demo uses `/subfolio-astro/`). |
| `SUBFOLIO_NOINDEX` | unset | `1` asks search engines not to index the site. |
| `SUBFOLIO_DEMO_BANNER` | shown | `0` hides the demo back-link banner. |
| `SUBFOLIO_PLAUSIBLE_SCRIPT_URL` | unset | The full Plausible script URL. Unset ships no analytics. |

`config/settings.yml` also holds two image keys, `strip_location` (default `true`)
and `strip_all_metadata` (default `false`). By default the build removes GPS and
other location data from the published copies of your images; your content files
are never changed. Only `true` or `false` are accepted. An optional
`site_footer_credit` key in the same file adds a credit line to the footer; it is
trusted HTML.

## What never publishes

Dot-prefixed files and folders (`.git`, `.env`, `.DS_Store`) and `-access` files are
never read or published. A symlink is followed only when its target stays inside the
content root.
