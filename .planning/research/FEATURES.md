# Feature Landscape: Cloudflare Pages vs. Workers Static Assets

**Domain:** Static site hosting migration (Astro 5, andre.blue)
**Researched:** 2026-04-22
**Confidence:** HIGH (official Cloudflare docs, verified across multiple sources)

---

## Summary

Workers Static Assets is feature-complete for this static site's needs. Every table-stakes
feature (custom domain, 404 pages, redirects, headers, analytics) is supported. The migration
is a configuration change, not a capability downgrade. The one meaningful behavior difference
is that Pages auto-injects Web Analytics; Workers does not -- but this site already uses the
manual beacon script in Head.astro, so no change is needed.

---

## Table Stakes: Pages vs. Workers Static Assets

| Feature | Pages | Workers Static Assets | Notes |
|---------|-------|----------------------|-------|
| Custom domain | Yes | Yes | Both require Cloudflare nameservers for full DNS automation. Pages also allows CNAME to pages.dev without CF nameservers; Workers does not support non-CF-managed nameservers at all. andre.blue is already on CF nameservers -- no issue. |
| 404 page | Yes (auto-detected) | Yes (explicit config required) | Pages auto-detects 404.html. Workers requires `not_found_handling = "404-page"` in wrangler config. This site has src/pages/404.astro so Astro will output 404.html -- just needs the config flag. |
| _redirects file | Yes | Yes | Identical syntax. Place in static asset output directory. Same 2,000 static + 100 dynamic rule limits. |
| _headers file | Yes | Yes | Fully supported as of 2025-2026. Same syntax. Place in static asset output directory. This project has no _headers file currently -- no action needed. |
| Static asset serving | Yes | Yes | Free tier, same caching behavior. |
| HTTPS / TLS | Yes (auto) | Yes (auto) | Workers issues certs automatically via Custom Domains config. |
| www redirect | Yes | Yes | Handled via Cloudflare DNS + redirect rules, same either way. |
| Branch previews | Yes (built-in) | Partial | Workers Builds supports preview deployments but with less branch configuration flexibility than Pages. Not relevant for this single-author personal site. |

---

## Differentiators: What Workers Adds Over Pages

| Feature | Value | Notes |
|---------|-------|-------|
| Observability (Workers Logs, Logpush, Tail Workers) | Better debugging | Not available on Pages at all. wrangler.json already has `observability.enabled: true`. |
| Durable Objects, Queues, Cron Triggers | Future extensibility | Not needed now but available if site ever adds dynamic features. |
| Source Maps | Better error tracing | Workers-only. |
| Workers Builds CI/CD | Replaces Pages CI/CD | Requires manual repo reconnect, but functionally equivalent for push-to-deploy. |

---

## Web Analytics

Pages has a one-click "automatically add the beacon script" feature. Workers does not have
this auto-injection.

**This does not affect andre.blue.** The site already uses the manual Cloudflare Web Analytics
beacon in Head.astro (confirmed: the component exists at src/components/Head.astro). If the
beacon script tag is already in the HTML, it will continue working identically on Workers.
No change required.

The beacon loads from static.cloudflareinsights.com and sends data to /cdn-cgi/rum -- both
work independently of whether the HTML was served by Pages or Workers.

Action required only if analytics were set up via Pages auto-injection and no manual script
tag exists in the HTML. Check Head.astro before migrating to confirm the tag is present.

---

## Custom Domain Migration

Pages assigns *.pages.dev subdomains. Workers assigns *.workers.dev subdomains. Neither
is the production domain.

For the production domain andre.blue (already on Cloudflare nameservers):

- Pages custom domain creates a CNAME DNS record pointing to the pages.dev origin.
- Workers Custom Domain creates its own DNS record pointing to the Worker.

These coexist in Cloudflare DNS. Migration path:
1. Deploy Worker with `[[routes]]` + `custom_domain = true` for andre.blue.
2. Cloudflare will create/update the DNS record automatically.
3. Validate the Worker serves correctly.
4. Disable or delete the Pages project.

There is no DNS downtime window if using Cloudflare's dashboard -- it handles the cutover.
The old Pages project does not need to be deleted immediately; it can remain until validated.
Cloudflare recommends deleting it for hygiene but there is no forced cutoff.

**Gotcha:** If the Pages project still has auto-deploys enabled and a git push triggers it,
Pages will re-point the domain back to the Pages deployment. Disable Pages auto-deploys
before or immediately after deploying the Worker.

---

## CI/CD

Pages CI/CD is built-in: connect repo, done. Workers uses Workers Builds, which requires:

1. Connect repository in the Workers dashboard (separate from Pages).
2. Set build command (`npm run build`) and output directory (`dist`).
3. Disable automatic deployments on the Pages project to prevent conflicts.

Workers Builds does not share Pages' environment variables. Any build-time vars (currently
none in this project) must be re-added in the Workers dashboard.

This project has no build-time secrets or environment variables, so the CI/CD migration is
purely a reconnect with no variable re-entry needed.

---

## wrangler.json: What Must Change

Current wrangler.json uses `pages_build_output_dir`, which is Pages-only config.

Workers Static Assets requires:

```json
{
  "name": "andre-blue",
  "compatibility_date": "2025-01-29",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "404-page",
    "html_handling": "auto-trailing-slash"
  }
}
```

Key changes:
- Remove `pages_build_output_dir`
- Add `assets.directory` (same path, just renamed)
- Add `assets.not_found_handling = "404-page"` (required for 404.html to work)
- Add `assets.html_handling = "auto-trailing-slash"` (recommended for Astro SSG output)
- Remove `compatibility_flags: ["nodejs_compat"]` unless a Worker script is added
  (not needed for pure static asset serving)

The `observability.enabled: true` block can stay -- it works on Workers.

---

## Anti-Features: What NOT to Do

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Leave Pages auto-deploy enabled during migration | Pages redeploy will re-claim the custom domain, overwriting the Workers DNS record on next git push | Disable Pages CI/CD immediately when deploying the Worker |
| Delete Pages project before validating Workers | No rollback if Workers config is wrong | Keep Pages project around for 24-48h after cutover, then delete |
| Add a Worker script file for pure static serving | Adds unnecessary complexity; static assets route without a worker script | Only add a worker script if server-side logic is needed |

---

## Feature Dependencies

```
Custom domain works on Workers -> andre.blue must be on CF nameservers (already true)
404 page works on Workers -> not_found_handling = "404-page" must be set in wrangler config
Web Analytics continuity -> beacon script must be in HTML (check Head.astro)
CI/CD continuity -> Workers Builds repo connection must be done before disabling Pages
```

---

## MVP Migration Checklist

Prioritize in order:

1. Update wrangler.json (rename assets config, add not_found_handling)
2. Confirm beacon script is in Head.astro (do not rely on Pages auto-inject)
3. Deploy with `wrangler deploy` (not `wrangler pages deploy`)
4. Attach custom domain andre.blue in Workers dashboard or via wrangler.toml routes
5. Validate 404 page, redirects, and analytics on live domain
6. Connect Workers Builds to git repo for push-to-deploy
7. Disable Pages auto-deploys
8. Delete Pages project after 24-48h confirmation window

---

## Sources

- https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/
- https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/
- https://developers.cloudflare.com/workers/static-assets/redirects/
- https://developers.cloudflare.com/workers/static-assets/headers/
- https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- https://developers.cloudflare.com/web-analytics/get-started/
- https://developers.cloudflare.com/pages/how-to/web-analytics/
- https://alex.zappa.dev/blog/cloudflare-pages-to-workers-migration/
