# Technology Stack

Astro 5 static site deployed to Cloudflare Pages, written in TypeScript with no UI framework or database.

**Analysis Date:** 2026-04-22

## Languages

**Primary:**
- TypeScript - all source files under `src/` (components, config, content schema)
- JavaScript - build config (`astro.config.mjs`, `src/pages/rss.xml.js`)
- Markdown - blog content in `src/content/blog/*.md`

**Markup/Style:**
- Astro component syntax (`.astro`) - pages and components in `src/`
- CSS - global styles in `src/styles/global.css`

## Runtime

**Environment:**
- Node.js (version not pinned; no `.nvmrc` or `.node-version` present)
- Cloudflare Workers runtime (production, via `nodejs_compat` compatibility flag)

**Package Manager:**
- npm
- Lockfile: `package-lock.json` present

## Frameworks

**Core:**
- Astro ^5.2.3 - static site generator and full build pipeline

**No UI framework** - no React, Vue, Svelte, or Solid configured

## Key Dependencies

**Production:**
- `@astrojs/rss` ^4.0.11 - RSS feed generation (`src/pages/rss.xml.js`)
- `@astrojs/sitemap` ^3.2.1 - auto-generated sitemap (configured in `astro.config.mjs`)
- `modern-normalize` ^3.0.1 - CSS normalization baseline
- `astro` ^5.2.3 - core framework

**Dev/Build:**
- `wrangler` ^3.107.2 - Cloudflare Pages deployment CLI

## Configuration

**TypeScript:**
- `tsconfig.json` extends `astro/tsconfigs/strict` with `strictNullChecks: true`

**Build:**
- `astro.config.mjs` - Astro config; sets `site: 'https://andre.blue'`, enables sitemap integration
- `wrangler.json` - Cloudflare Pages config; output dir `./dist`, compatibility date `2025-01-29`, observability enabled

**Content:**
- `src/content.config.ts` - defines `blog` collection using Astro glob loader, schema requires `title` (string) and `pubDate` (date)

## Build Commands

```bash
npm run dev        # astro dev (local development server)
npm run build      # astro build (static output to ./dist)
npm run deploy     # astro build && wrangler pages deploy
```

## Platform Requirements

**Development:**
- Node.js with npm

**Production:**
- Cloudflare Pages (static site hosting)
- Deployment via Wrangler CLI

---

*Stack analysis: 2026-04-22*
