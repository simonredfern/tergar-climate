# Tergar Climate

The website for Tergar Climate, the Climate Special Interest Group of the Tergar Meditation Community: plain HTML and CSS, no build step, hosted on GitHub Pages at tergarclimate.org. It replaces the earlier Notion / Super site.

## Files

| File | What it is |
| --- | --- |
| `docs/index.html` | Home page |
| `docs/resources.html` | Podcasts, notes, trainings and books |
| `docs/notes-on-just-transition.html` | Notes on Just Transition |
| `docs/notes-on-concrete.html` | Notes on Concrete |
| `docs/tergar-climate-anz.html` | Tergar Climate ANZ (work in progress) |
| `docs/styles.css` | All styling; colours and fonts are at the top |
| `docs/images/` | Pictures used on the pages |
| `docs/CNAME` | Tells GitHub Pages to serve `tergarclimate.org` |
| `docs/robots.txt`, `docs/sitemap.xml` | For search engines |

The old addresses such as `tergarclimate.org/resources` keep working, because GitHub Pages serves `resources.html` for them.

## Adding a page

Copy one of the notes pages, change its title and text, and add a link to it in the navigation at the top of every page (the `<nav class="site-nav">` block) and in `docs/sitemap.xml`.

## Previewing

Open `docs/index.html` in a browser, or run `python3 -m http.server -d docs` and visit http://localhost:8000.

## Going live (one-time setup)

### 1. Turn on GitHub Pages

Repo → **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.

### 2. Point the domain

tergarclimate.org currently points at Super. At the domain registrar, remove the Super records and add:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | simonredfern.github.io |

### 3. Set the custom domain

Repo → **Settings → Pages → Custom domain** → enter `tergarclimate.org` → Save. Wait for the DNS check to pass, then tick **Enforce HTTPS**.

The `docs/CNAME` file already holds the domain, so Pages keeps the setting across pushes. Once the site is live on GitHub Pages, cancel the Super subscription.

## Licence

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
