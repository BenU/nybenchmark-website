# Agent Context

This file provides essential context for Claude Code sessions working on the NY Benchmarking Project blog/marketing site.

## Project Overview

- **Site:** https://nybenchmark.org
- **Companion app:** https://benchmarkusa.org (separate repo: `../nybenchmark-app`)
- **Purpose:** Jekyll blog and marketing site for the New York Benchmarking Project, a civic-tech initiative comparing financial data across NY State local governments
- **Repo:** https://github.com/BenU/nybenchmark-website

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Static site generator | Jekyll 4.4.x |
| Theme | Minima 2.5 (default, no custom skin) |
| Hosting | GitHub Pages (legacy/automatic build) |
| Domain | nybenchmark.org (via Cloudflare) |
| Plugins | jekyll-feed (RSS), jekyll-sitemap, jekyll-seo-tag (via Minima) |

## Site Structure

```
├── _config.yml              # Jekyll configuration
├── _includes/
│   ├── custom-head.html     # Custom CSS + Schema.org JSON-LD
│   ├── header.html          # Custom nav (overrides Minima): Blog, Methods, Roadmap, About, Data App
│   ├── footer.html          # Custom 3-column footer (overrides Minima): contact, site links, app deep links
│   ├── cta-banner.html      # Reusable CTA banner (included on content pages and blog posts)
│   ├── head.html            # Head with SEO, analytics, custom-head include
│   └── google-analytics.html # GA4 snippet
├── _layouts/
│   ├── home.html            # Homepage layout (overrides Minima)
│   └── post.html            # Blog post layout with CTA banner + social sharing
├── _posts/                  # Blog posts
├── assets/images/           # OG image, post images
├── index.md                 # Home page: stats bar, CTA cards, deep links to app
├── about.md                 # About page (layout: page)
├── methods.md               # Methodology (layout: page)
├── data.md                  # Data explorer page (not in nav, kept for existing links)
├── for-llms.md              # LLM context page (sitemap: false)
├── robots.txt               # Crawler directives, references llms.txt
├── llms.txt                 # LLM-readable project context
├── Makefile                 # Local dev: make serve, make install, make build
├── Gemfile / Gemfile.lock   # Ruby dependencies
└── AGENTS.md                # This file
```

## Blog Post Conventions

All posts use this front matter pattern:

```yaml
---
layout: post
title: "Post Title"
date: YYYY-MM-DD
description: "SEO-friendly description for meta tags and social sharing."
categories: [category1, category2]
tags: [tag1, tag2, tag3]
author: Ben Unger
---
```

- **`description`** is used by `jekyll-seo-tag` for `og:description`, `meta description`, and Twitter Cards
- **`categories`** and **`tags`** generate archive pages via Minima and help with SEO topic clustering
- **`date`** should always be explicit to ensure correct `article:published_time`
- **`image`** can be set per-post to override the site-wide default `og:image`

## Editorial Workflow

For substantive blog-writing or editorial work, default to a two-step workflow:

1. Produce a short revision memo with argument-level recommendations, source changes, and sample replacement text.
2. Do not edit the draft until the user approves the direction.

Use direct draft edits immediately only for mechanical fixes such as front matter, broken links, malformed citations, or preview/build issues.

## SEO & Discoverability

| Component | Implementation |
|-----------|---------------|
| Meta tags / OpenGraph / Twitter Cards | `jekyll-seo-tag` (bundled with Minima) |
| Schema.org JSON-LD | Auto-generated `BlogPosting` per post + custom blocks in `custom-head.html` |
| Default OG image | `https://benchmarkusa.org/og-tax-calculator.png`, the app's own picture (set in `_config.yml`) |
| RSS/Atom feed | `jekyll-feed` plugin → `/feed.xml` |
| Sitemap | `jekyll-sitemap` plugin → `/sitemap.xml` |
| robots.txt | Manual, allows all bots, references sitemap and `llms.txt` |
| LLM context | `llms.txt` + `/for-llms` page (excluded from sitemap) |
| Google Search Console | Registered, sitemap submitted |

## Deployment

Push to `main` triggers GitHub Pages automatic build. Monitor build status at:
https://github.com/BenU/nybenchmark-website/actions

After deploying new posts, request indexing in Google Search Console via URL Inspection.

Important: GitHub Pages deploys for this repo do **not** update the production blog at
`https://benchmarkusa.org/blog`. That production blog is served by `../nybenchmark-app`
from synced static output in `public/blog`.

For any production-facing blog change:

1. Merge the change in `nybenchmark-website`
2. Rebuild/sync the blog into `nybenchmark-app`
3. Deploy `nybenchmark-app`
4. Verify the live `/blog` URLs on `benchmarkusa.org`

Concrete commands:

From this repo:

```bash
make build-benchmarkusa-blog
```

That builds the production-subpath blog into:

- `/tmp/benchmarkusa-blog-site`

From `../nybenchmark-app` for local preview/sync:

```bash
./script/sync_benchmarkusa_blog.sh
```

That syncs the built output into:

- `public/blog`

Important:

- The `nybenchmark-app` deploy workflow automatically checks out
  `nybenchmark-website`, builds the blog, syncs it into `public/blog`,
  and deploys the Rails app.
- Local manual sync is useful for previewing and smoke-testing, but is
  not required for production once the website PR is merged and the app
  deploy runs.

## Post-Deploy Verification

After pushing to `main`, verify the deploy succeeded and changes are live. Cloudflare CDN may serve stale content briefly after a build completes.

1. **Confirm build succeeded:**
   ```bash
   gh api repos/BenU/nybenchmark-website/actions/runs --jq '.workflow_runs[0] | {status, conclusion, head_sha: .head_sha[:7]}'
   ```

2. **Verify affected pages return 200** (check homepage + any pages that were added or changed):
   ```bash
   curl -s -o /dev/null -w "%{http_code}" https://nybenchmark.org/
   curl -s -o /dev/null -w "%{http_code}" https://nybenchmark.org/<path-to-changed-page>
   ```

3. **Spot-check meta tags** on any page where front matter, `_config.yml`, or `custom-head.html` changed:
   ```bash
   curl -s https://nybenchmark.org/<path> | grep -E 'og:(title|description|image|url|type)|twitter:(card|image)'
   ```

4. **Verify homepage links** if posts were added, removed, or renamed:
   ```bash
   curl -s https://nybenchmark.org/ | grep -o 'href="[^"]*"'
   ```

Use `WebFetch` sparingly for meta tag checks -- it strips `<head>` content during markdown conversion. Use `curl` via Bash instead.

## Local Development

Requires Ruby 3.4.7 via `rbenv` (this repo is pinned with `.ruby-version`; macOS system Ruby is too old for Jekyll 4.4).

```bash
make install    # bundle install
make serve      # serve drafts with benchmarkusa.org blog config → http://127.0.0.1:4000/blog/
make build      # jekyll build (no server)
jserve          # shell alias, same as make serve
```

Note: changes to `_config.yml` require a server restart (Jekyll does not live-reload config changes).

## Design System

The site uses Minima 2.5 with custom overrides in `custom-head.html`:

- **Brand color:** `#1a5276` (navy) — used for headings, CTA buttons, card borders, hover states
- **Hover accent:** `#2980b9` (medium blue) — CTA button hover
- **Stats bar:** Horizontal stat counters on the landing page
- **CTA cards:** 2x2 grid of deep-link cards to app features (landing page only)
- **CTA banner:** Light blue banner (`#f0f6fa`) included at the bottom of all content pages and blog posts via `cta-banner.html`
- **Footer:** 3-column layout — contact/tagline, site links, app deep links

When adding new pages (layout: page), include `{% include cta-banner.html %}` at the bottom of the content. **Do not** include it in blog posts — the `post.html` layout already includes the CTA banner automatically, and adding it in the post body creates a duplicate.

## Important Constraints

- **The application repo (`nybenchmark-app`) is private.** Do not add links to its GitHub repo on public-facing pages. The blog repo is public.
- **No open-source references.** The project is described as a "civic-tech initiative", not "open-source". This was intentionally changed site-wide.
- **Data counts:** The platform currently has 15.3M+ data points (as of March 2026). Update this number when it changes significantly. See also `../nybenchmark-app/CLAUDE.md` "Data Count References" for the full list of places counts appear across both repos.

## Known Issues

- Duplicate `WebSite` Schema.org block on homepage (one from `jekyll-seo-tag`, one from `custom-head.html`)
- `jekyll-seo-tag` renders author as `@type: Person` but config value `"New York Benchmarking Project"` is an organization
- No Twitter/X account configured (`twitter:site` tag is absent)
- Sass `@import` deprecation warnings from Minima 2.5 (cosmetic, no functional impact — will be resolved when Minima updates)

## TODO

1. [x] **Verify deploy** — Fifty-state review post confirmed live at `https://nybenchmark.org/2026/02/02/state-local-government-financial-data.html`. GitHub Actions outage resolved by pushing an empty commit to retrigger the build.
2. [x] **Request GSC indexing** — New post URL submitted in Google Search Console via URL Inspection.
3. [x] **Landing page redesign** — Stats bar, CTA button + deep-link cards, removed old single text link.
4. [x] **Nav/footer overhaul** — Blog + external Data App link in nav; 3-column footer with site links and app deep links.
5. [x] **Remove open-source references** — Removed site-wide; app repo links removed from public pages.
6. [x] **Update data counts** — All references updated from 975K/661K to 2.1M+.

## Companion Repo

The Rails data application lives at `../nybenchmark-app`. See its `CLAUDE.md` for development context, domain rules, and TODO list. Changes to the app require Docker, feature branches, CI (`dci`), and Kamal deploy.
