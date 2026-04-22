# Architecture

Static personal site built with Astro, deployed to Cloudflare Pages.

**Analysis Date:** 2026-04-22

## Pattern Overview

**Overall:** Static Site Generation (SSG) with content collections

**Key Characteristics:**
- All pages are pre-rendered at build time -- no server-side rendering
- Content is authored in Markdown; Astro's content collection pipeline types and validates it
- No client-side routing -- each page is a plain HTML file served from Cloudflare's CDN
- Scoped component styles; no global CSS framework

## Layers

**Content Layer:**
- Purpose: Source of truth for blog posts
- Location: `src/content/blog/`
- Contains: Markdown files with YAML frontmatter (`title`, `pubDate`)
- Depends on: Schema defined in `src/content.config.ts`
- Used by: Blog index page and dynamic slug page via `getCollection("blog")`

**Content Configuration:**
- Purpose: Defines and validates the `blog` collection schema
- Location: `src/content.config.ts`
- Contains: Zod schema requiring `title` (string) and `pubDate` (coerced date)
- Depends on: Nothing external
- Used by: Astro's build pipeline and any page calling `getCollection`

**Pages Layer:**
- Purpose: Defines URL routes and assembles HTML output
- Location: `src/pages/`
- Contains: `.astro` page files and one `.js` endpoint (`rss.xml.js`)
- Depends on: Components layer, content layer, global styles
- Used by: Astro's file-based router

**Components Layer:**
- Purpose: Shared UI fragments composed into pages
- Location: `src/components/`
- Contains: `Head.astro`, `Nav.astro`, `Footer.astro`, `Socials.astro`
- Depends on: `src/styles/global.css` (imported by pages, not components directly)
- Used by: All pages

**Styles:**
- Purpose: Global typography and reset
- Location: `src/styles/global.css`
- Imported at the top of each page's frontmatter block
- `modern-normalize` CSS reset is also imported per page

## Data Flow

**Blog post rendering:**

1. `src/content/blog/*.md` files are the source
2. `src/content.config.ts` declares the `blog` collection with a Zod schema
3. `src/pages/blog/[...slug].astro` calls `getCollection("blog")` inside `getStaticPaths()`
4. Astro generates one static route per post, using `post.id` as the URL slug (e.g., `/blog/2014-03-03-standing-desk-experiment/`)
5. The post entry is passed as `Astro.props` (typed as `CollectionEntry<"blog">`)
6. `render(post)` produces a `Content` component that renders the Markdown body
7. Output is a fully static HTML file at `dist/blog/<slug>/index.html`

**Blog index rendering:**

1. `src/pages/blog/index.astro` calls `getCollection("blog")` directly (no `getStaticPaths` needed -- fixed route)
2. Posts are sorted descending by `pubDate`
3. Each post links to `/blog/${post.id}/`
4. The first non-empty line of `post.body` is used as an excerpt (stripped of Markdown link syntax)

**RSS feed:**

1. `src/pages/rss.xml.js` exports a `GET` handler (Astro endpoint)
2. Calls `getCollection("blog")` and maps posts to RSS items
3. Uses `context.site` (set to `https://andre.blue` in `astro.config.mjs`) for absolute URLs
4. Output is a static `dist/rss.xml` file

**Home page:**

- `src/pages/index.astro` is a standalone page with no content collection dependency
- Renders name heading + `Socials` component centered on the viewport

## Routing Model

Astro uses file-based routing. All routes are statically generated at build time.

| File | Route | Type |
|------|-------|------|
| `src/pages/index.astro` | `/` | Static page |
| `src/pages/blog/index.astro` | `/blog/` | Static page |
| `src/pages/blog/[...slug].astro` | `/blog/<post-id>/` | Dynamic static routes via `getStaticPaths` |
| `src/pages/rss.xml.js` | `/rss.xml` | Static endpoint |
| `src/pages/404.astro` | `/404` | Error page |

The `[...slug]` catch-all param is populated with `post.id`, which Astro derives from the filename (e.g., `2014-03-03-standing-desk-experiment.md` -> id `2014-03-03-standing-desk-experiment`).

## Component Relationships

```
index.astro
  Head (title prop)
  Socials (no theme prop -> light styling)
  Footer

blog/index.astro
  Head (title prop)
  Nav
    Socials (theme="dark")
  Footer

blog/[...slug].astro
  Head (title from post.data.title)
  Nav
    Socials (theme="dark")
  Content (rendered Markdown)
  Footer
```

**Socials component theming:** Accepts an optional `theme` prop. When `theme="dark"`, text is white and links are small/inline (for use in Nav). Default (no prop) renders larger block links for the home page.

**Footer:** Contains only the Cloudflare Web Analytics beacon script. No visible UI.

## Build and Deploy Pipeline

**Build:**
```
npm run build
  -> astro build
  -> Reads src/content/blog/*.md
  -> Validates frontmatter against content.config.ts schema
  -> Runs getStaticPaths for [..slug].astro
  -> Renders all pages to dist/
  -> Generates dist/sitemap-*.xml via @astrojs/sitemap
  -> Generates dist/rss.xml via rss.xml.js endpoint
```

**Deploy:**
```
npm run deploy
  -> astro build (above)
  -> wrangler pages deploy
  -> Uploads dist/ to Cloudflare Pages
  -> Served from https://andre.blue
```

**Configuration files involved:**
- `astro.config.mjs` -- sets `site` URL and registers sitemap integration
- `wrangler.json` -- names the project `andre-blue`, points to `./dist`, sets `nodejs_compat` flag
- `tsconfig.json` -- extends `astro/tsconfigs/strict`, enables `strictNullChecks`

## Cross-Cutting Concerns

**Analytics:** Cloudflare Web Analytics beacon injected via `Footer.astro` on every page. Token is hardcoded in the component (non-secret, client-side only).

**Email obfuscation:** `Socials.astro` constructs the `mailto:` href at runtime via a client-side script to avoid bots scraping a static email address.

**No authentication, no database, no server runtime.** The site is entirely static files.

---

*Architecture analysis: 2026-04-22*
