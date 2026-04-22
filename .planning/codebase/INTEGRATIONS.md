# External Integrations

Minimal external surface: Cloudflare Pages for hosting, Google Fonts CDN for typography. No backend services, databases, auth, or third-party APIs.

**Analysis Date:** 2026-04-22

## Deployment & Hosting

**Cloudflare Pages:**
- Config: `wrangler.json`
- Output dir: `./dist`
- Compatibility date: `2025-01-29`
- Compatibility flags: `nodejs_compat`
- Observability: enabled (Cloudflare built-in)
- Deployed via: `wrangler pages deploy` (npm run deploy)
- No Cloudflare bindings configured (no KV, D1, R2, AI, or service bindings)

## CDN & External Assets

**Google Fonts CDN (themes.googleusercontent.com):**
- Referenced in `src/styles/global.css`
- Fonts loaded: Ubuntu Medium, Ubuntu Light (WOFF format)
- URLs:
  - `https://themes.googleusercontent.com/static/fonts/ubuntu/v4/OsJ2DjdpjqFRVUSto6IffLO3LdcAZYWl9Si6vvxL-qU.woff`
  - `https://themes.googleusercontent.com/static/fonts/ubuntu/v4/_aijTyevf54tkVDLy-dlnLO3LdcAZYWl9Si6vvxL-qU.woff`
- Note: Uses legacy `themes.googleusercontent.com` URL, not the standard `fonts.googleapis.com` / `fonts.gstatic.com` pattern

## Sitemap

**@astrojs/sitemap:**
- Auto-generates `/sitemap-index.xml` at build time
- Configured in `astro.config.mjs`
- No external service; file is generated and served statically

## RSS Feed

**@astrojs/rss:**
- Generates `/rss.xml` at build time
- Implemented in `src/pages/rss.xml.js`
- No external feed service; fully self-hosted

## Environment Variables

**Required:** None. No env vars are referenced in any source file.

**Wrangler vars:** None configured in `wrangler.json` (vars block commented out).

**Secrets:** None. No secrets manager or secret references detected.

## Authentication & Identity

**No auth layer.** This is a fully public static site with no login, session management, or identity provider.

## Database & Storage

**No database.** Content is sourced from Markdown files in `src/content/blog/`.

**No file storage service.** Images are committed to `public/img/` and served statically.

**No caching layer** beyond what Cloudflare Pages provides by default (CDN edge caching).

## Monitoring & Observability

**Cloudflare Observability:** enabled via `wrangler.json` (`"observability": { "enabled": true }`). This provides basic request analytics through the Cloudflare dashboard at no additional setup cost.

**No third-party error tracking** (no Sentry, Datadog, etc.).

**No analytics script** (no Google Analytics, Plausible, Fathom, etc.) detected in any Astro component or page.

## CI/CD

**No CI pipeline configured.** No `.github/workflows/`, `.circleci/`, or similar files present. Deployment is manual via `npm run deploy`.

## Webhooks & Callbacks

**Incoming:** None.

**Outgoing:** None.

---

*Integration audit: 2026-04-22*
