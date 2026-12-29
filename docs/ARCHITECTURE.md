# Architecture

A static site built with [Eleventy](https://www.11ty.dev/) (v3) and deployed to Cloudflare Workers as static files. There is no backend: everything dynamic runs in the browser, and flood data is fetched live from each publisher's server.

This file covers the site as a whole. Each tool has its own docs:

- [`MAP.md`](MAP.md): the map page (`site/js/map/`)
- [`RESOURCES.md`](RESOURCES.md): the tool dataset, the tool list, the compare page and per-tool pages
- [`COUNTY-PROFILES.md`](COUNTY-PROFILES.md): the county-profiles tool

Eleventy's source root is `site/`; everything under it is hand-authored and Eleventy-aware. Root-level files (`docs/`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `LICENSE*`, and the county-profiles build scripts under `scripts/`) are project files, not site source.

## Pages

Routes are grouped by tool rather than flat at the root, so a page's URL and its template's path under `site/` match.

| Page | Source | Purpose |
|---|---|---|
| `/` | `site/index.njk` | Landing page: explains the tools and links to each |
| `/map/` | `site/map/index.njk`, `site/js/map/` | The map |
| `/map/embed/` | `site/map/embed/index.njk`, `site/_includes/map-panel.njk`, `site/js/map/embed.js` | The map for an `<iframe>`: same entry point and panel include as `/map/`, no header or footer, canonical `/map/`, not in the sitemap. See [`MAP.md`](MAP.md#embed) |
| `/compare/` | `site/compare/index.njk`, `site/js/sources.js` | Filterable tool grid and compare picker |
| `/compare/side-by-side/` | `site/compare/side-by-side.njk`, `site/js/compare.js`, `site/js/resource-detail.js` | Side-by-side comparison of two or three tools (`?resources=` ids), rendered in the browser |
| `/compare/resource/<id>/` | `site/compare/resource.njk`, `site/data/resourceDetailSchema.json` | One generated page per entry in `site/data/resources.json`; its sections come from the detail schema |
| `/compare/about/` | `site/compare/about.njk` | How the comparison's sources were chosen, and what was left out |
| `/about/` | `site/about/index.njk` | Project history, author, disclaimers |
| `/about/licenses/` | `site/about/licenses.njk`, `site/_data/credits.json`, `site/_data/licenseTypes.json` | Licenses and credits |
| `/data/` | `site/data/index.njk` | Landing page for the raw JSON datasets |
| `/404.html` | `site/404.njk` | Custom 404, excluded from the sitemap |
| `/sitemap.xml` | `site/sitemap.njk` | Generated from every page Eleventy knows about |

County Profiles routes are documented in [`COUNTY-PROFILES.md`](COUNTY-PROFILES.md).

## Build and deploy

- `.eleventy.js`: `dir.input` is `site/`; `.njk` and `.md` files are templates (READMEs under `site/data/` are ignored). It registers the `aboutPages` collection (below) and the `reportUrl` filter, which builds the pre-filled new-issue URL for `.github/ISSUE_TEMPLATE/data-problem.yml` (see [`COUNTY-PROFILES.md`](COUNTY-PROFILES.md#reporting-a-problem)). It registers the `resourceSections` filter (from `site/js/resource-detail.js`) used by `compare/resource.njk`, and the chart-geometry filters (from `scripts/county-profiles/template-helpers.mjs`) used by County Profiles. The config function is async because `d3-scale` and `d3-array` are ESM-only and are loaded with a dynamic `import()`; the CI Node 20 can't `require()` them. `site/css/`, `site/js/` and `site/img/` are passthrough-copied whole to their same relative path under the output root; `site/data/` is passthrough-copied by a `**/*.json` glob rather than as a whole directory, because `site/data/index.njk` lives in the same folder as the JSON it lists — a whole-directory copy would also raw-copy that template's `.njk` source into the output alongside its rendered page. `LICENSE`, `robots.txt` and `_redirects` (Cloudflare's redirect rules, which forward the old `/compare/tool/<id>/` pages) stay at the repo root and are passthrough-copied from there. `LICENSE-CONTENT.md` also stays at the repo root but is deliberately *not* passthrough-copied — it's a GitHub-browsing convenience (a second license-declaration file alongside `LICENSE`, since GPLv3 code and CC BY content are different licenses), not a page the live site serves; the licenses page links to CC BY's deed directly instead. `pathPrefix` is `/` (the site is served from the root of seachangeatlas.org); use the `url` filter for every internal link (front-matter values can't use filters, so `footerAttribution` uses relative paths like `../map/`, and County Profiles' generated `canonical` and citation URLs are built from `site.url`).
- `wrangler.jsonc`: tells Cloudflare Workers to serve `_site/` as static files, with `404.html` for unknown addresses. Cloudflare is connected to the repository: on a push to `main` it runs `npx eleventy`, then the deploy command. Those commands, the production branch and the custom domain are set in the Cloudflare dashboard, not in this repository. A repository ruleset requires a pull request for every change to `main`, so in practice the push is a merge; County Profiles data arrives the same way, as a PR opened by `county-profiles.yml` (see [`COUNTY-PROFILES.md`](COUNTY-PROFILES.md#the-workflow)).
- `.claude/launch.json`: defines the `eleventy-dev` preview server on port 8080.
- Local dev: see the [README](../README.md#run-it-locally).

## Templates

`site/_includes/base.njk` wraps every page: head metadata (title, description, Open Graph and Twitter tags, canonical URL from `site/_data/site.js`), fonts, the header and footer includes, and scripts. `map-panel.njk` is the layer panel markup, included by `map/index.njk` and `map/embed/index.njk` so both render the same controls. `header.njk` renders the logo (`img/casca-logo.svg`, decorative since the site name sits beside it) and the nav; the browser-tab icon is `img/favicon.svg`, linked from `base.njk`. Both are SVG exports that were slimmed with `svgo`, which is worth repeating if they are re-exported from Inkscape; `footer.njk` renders the copyright/license line, mirrors the header's top-level links (Map, Compare resources, County profiles, About, Licenses), and shows each page's `footerAttribution`. On the map page the footer collapses into a `<details>` because the page is a fixed-viewport app shell.

Front-matter keys the layout understands:

| Key | Effect |
|---|---|
| `title`, `description` | Page title and meta/OG description. `base.njk` renders any " — " in a title as " | " (in `<title>`, `og:title` and `twitter:title`) |
| `nav` | Which header link gets `aria-current` |
| `bodyClass` | Class on `<body>` (`map-page` switches the footer to its compact form) |
| `leaflet: true` | Loads Leaflet, esri-leaflet and leaflet.locatecontrol (CSS and JS) |
| `mapModuleEntry` | Adds a `<script type="module">` for the map entry point |
| `extraScripts` | Extra plain `<script>` files (`compare/index.njk`, `compare/side-by-side.njk`, `toc.js` on pages with a table of contents, and `print-details.js` on the County Profiles changelog) |
| `subtitle`, `subtitleLink` | A hero subtitle: `subtitle` is the page's own text, `subtitleLink` is `{text, href}` (a site path, run through `url`) appended by `_includes/hero-subtitle.njk`, which a hero includes after its `<h1>`. A subtitle starting "PETER:" is a placeholder: it renders and the build warns, naming the page |
| `canonical` | Overrides the canonical and Open Graph URL with a full URL (the dated County Profiles snapshot and print pages point at the current profile); takes precedence over `canonicalPath` |
| `embed: true` | Skips the header and footer includes (the embed page) |
| `canonicalPath` | Overrides the canonical and `og:url` path (default `page.url`); the embed sets `/map/` |
| `ogImage` | Social preview image; defaults to `img/preview-map.png` |
| `footerAttribution` | Per-page attribution text shown in the footer |

Third-party scripts come from unpkg at pinned versions with Subresource Integrity hashes (`base.njk` for Leaflet, esri-leaflet and locatecontrol; `js/map/basemaps.js` for the lazily loaded MapLibre pair). When bumping one, regenerate its hash. `img/preview-map.png` and `img/preview-sources.png` are screenshots used on the landing page and as social previews; they are not generated, so refresh them by hand when those pages change substantially.

### Theming

The theme's custom properties are defined in `site/css/style.css` three times: `:root` (light), `[data-theme="dark"]`, and the `prefers-color-scheme: dark` block (which skips `[data-theme="light"]`). Each also sets `color-scheme`, so native controls (option lists, scrollbars, autofill) draw to match, and `select option` / `optgroup` carry the theme's `--paper` and `--ink` explicitly for browsers that ignore `color-scheme`. There is no visible toggle yet; the site follows the operating system, and a toggle only has to set `data-theme` on `<html>`.

### Table of contents component

`site/_includes/toc.njk` plus `site/js/toc.js` give a page a sticky left-hand table of contents (a top block on narrow screens). To use it: wrap the page body in `<div class="wrap page-toc">`, `{% include "toc.njk" %}`, put the content in a container with `data-toc-source`, and add `/js/toc.js` to `extraScripts`. The script lists the container's `<h2>` headings, adds slug ids to any that lack one, and highlights the section in view. `about/licenses.njk` is the reference example, and `about/index.njk` uses it too; adopting it needed no changes to a page's prose.

### About sections

Each tool's About is a section of subpages rather than one long page. The shared layout is `site/_includes/about-section.njk`: a hero, a sidebar that lists the tool's About subpages and, beneath them, the page's own "On this page" list (`toc.njk`), then the page body. It wraps `content`, so a subpage can be `.njk` (when it needs template data) or `.md`.

A subpage opts in with front matter, usually through a directory data file such as `site/county-profiles/about/about.json`:

| Key | Effect |
|---|---|
| `layout: about-section.njk` | Uses the shared layout |
| `aboutSection` | The tool's key in `site/_data/aboutSections.json` (`tools`: name, home link, CSS class) |
| `aboutKind` | `overview`, `methodology`, `economy`, `data` or `changelog`. The sidebar lists a tool's subpages in that fixed order (`aboutSections.json` `kinds`); a tool skips any it does not need |
| `aboutWide` | `true` lets the body fill the width, for a page with wide tables |
| `heading`, `lede` | The hero's title (the overview defaults to "About <tool>") and one-line lede |

The sidebar is built from the `aboutPages` collection (`.eleventy.js`: every page with `aboutSection` and `aboutKind`), filtered to the tool, so adding a subpage is adding one file. `.eleventy.js` reads `aboutSections.json` with `require()` at startup (for the `kinds` order), so a running dev server must be restarted after a page type is added or renamed; it does not pick up the change on reload. The Map, Compare and site About pages are meant to adopt this layout.

## Data

| File | Used by | Notes |
|---|---|---|
| `site/data/resources.json` | `site/_data/resources.js` (build time, feeds `compare/resource.njk`) and `site/js/sources.js` and `site/js/compare.js` (browser fetch) | The tool dataset and the **single source of truth for per-tool status**. See [`RESOURCES.md`](RESOURCES.md). |
| `site/data/resourceDetailSchema.json` | `site/_data/resourceDetailSchema.js` (build time, feeds `compare/resource.njk`) and `site/js/compare.js` (browser fetch) | Section and row layout for a tool's detail view, shared by the tool page and the compare page. See [`RESOURCES.md`](RESOURCES.md#detail-layout-tooldetailschema). |
| `site/_data/resourceTagMasters.js` | `compare/resource.njk` | Distinct tag values per tag-table field across all tools, computed once at build time from `site/js/resource-detail.js`. |
| `site/_data/credits.json` | `about/licenses.njk` | Every third-party library, dataset and service credited on `/about/licenses/`, alphabetical within each category. A credit line (`attribution`) is present only where the license requires one. |
| `site/_data/licenseTypes.json` | `about/licenses.njk` | License names and links to their texts, referenced by key from `credits.json`. Rationale for what is used: [`LICENSING.md`](LICENSING.md). |
| `site/_data/site.js` | `base.njk`, `index.njk` | Deployed site URL and name for canonical and Open Graph tags, and `repo`, the GitHub repository URL: every link to the repository that a template builds (the County Profiles "Report a problem" link, through the `reportUrl` filter in `scripts/county-profiles/report-link.js`) takes it from here, never hardcoded |
| `site/data/cosmos-layers.json` | `site/js/map/layers/cosmos-layer.js` | URL and layer-name templates for CoSMoS. See [`MAP.md`](MAP.md#local-configuration-cosmos). |

County Profiles has its own data: `site/data/countyProfileSchema.json` (the snapshot schema and vocabularies), `site/_data/countySpine.json` (the hand-authored county list), `site/_data/opcGaugeProjections.json` (the hand-transcribed sea level rise projections behind the timing table), the placeholder fixtures in `site/_data/countyProfileFixtures/`, and the snapshot archive at `site/data/county-profiles/`, all loaded and validated at build time by `site/_data/countyProfiles.js`. This is the one place the site stores data rather than loading it live; see [`DECISIONS.md`](DECISIONS.md#county-profiles-store-derived-data-in-the-repo) and [`COUNTY-PROFILES.md`](COUNTY-PROFILES.md).

`site/data/index.njk` renders `/data/`, the landing page listing the JSON files above. The county-profiles directory's own README is a repo-facing note only, deliberately not JSON so it isn't served.

`reference/sea-the-future-prototype.html` is the original single-file, map-less prototype, kept for reference. It lives at the repo root, not under `site/`, since it isn't part of the deployed site — it is never passthrough-copied or linked from anywhere.

## Documentation conventions

- Don't restate per-tool status or tool counts in prose. Link to `data/resources.json` or the comparison page; derive counts in templates (`{{ resources | length }}`).
- Update the relevant doc in the same change as the code it describes.
- Docs name files, modules and identifiers; verify they still exist when editing.
