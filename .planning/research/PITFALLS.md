# Domain Pitfalls: Cloudflare Pages -> Workers Static Assets Migration

**Domain:** Static site (Astro 5) migration from Cloudflare Pages to Workers Static Assets
**Researched:** 2026-04-22
**Confidence:** HIGH - sourced from official Cloudflare docs + multiple production migration reports

---

## Critical Pitfalls

Mistakes that cause broken deployments, silent 404s, or production downtime.

---

### Pitfall 1: Wrong Config Key (pages_build_output_dir vs assets.directory)

**What goes wrong:** The current wrangler.json uses `"pages_build_output_dir": "./dist"` which is a Pages-only key. When you run `wrangler deploy` (not `wrangler pages deploy`), this key is silently ignored. The Worker deploys with no assets directory configured, resulting in a Worker with no static files - every request returns an error or a blank response.

**Why it happens:** Both keys look similar and both appear in wrangler docs. There is no warning when the Pages key is present in a Workers deployment context. wrangler does not error - it just ignores the unknown key.

**Consequences:** Deployment appears to succeed. Live site returns errors on every request.

**Prevention:** Replace `pages_build_output_dir` with the `assets` block:
```json
"assets": {
  "directory": "./dist"
}
```
Remove `pages_build_output_dir` entirely. Do not leave both in the file.

**Detection:** After deploying, curl the root URL. If you get a non-200 or no HTML body, check wrangler.json for the `pages_build_output_dir` key.

**Source:** https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/

---

### Pitfall 2: Missing not_found_handling - 404 Pages Stop Working

**What goes wrong:** On Pages, the 404.html file was auto-detected. On Workers Static Assets, you must explicitly configure `not_found_handling`. Without it, requests to non-existent paths return a generic response with a null body instead of your custom 404 page.

**Why it happens:** Workers Static Assets requires explicit routing configuration. Pages used heuristics (presence of 404.html, index.html). Workers does not.

**Consequences:** Broken links on your site return a blank page with no HTTP error page. Crawlers and users see nothing instead of your 404 page.

**Prevention:** Add to the `assets` block in wrangler.json:
```json
"assets": {
  "directory": "./dist",
  "not_found_handling": "404-page"
}
```
This tells Workers to look for the nearest 404.html when a path does not match.

**Detection:** After deploying, curl a non-existent path (e.g., `/does-not-exist`). Verify the response is your 404.html content with HTTP 404 status.

**Source:** https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/

---

### Pitfall 3: DNS Conflict Blocks Deployment

**What goes wrong:** If you add a Workers route or Custom Domain in wrangler.json for `andre.blue`, but Cloudflare DNS already has a CNAME record pointing that domain to the Pages project, `wrangler deploy` will error. You cannot create a Custom Domain on a hostname with an existing CNAME record.

**Why it happens:** Pages sets up a CNAME record for your custom domain automatically. That record is still live when you try to attach the same domain to a Worker.

**Consequences:** Deployment fails with an error. The workaround requires manually deleting DNS records through the Cloudflare dashboard before deploying.

**Prevention:** Before deploying with Workers:
1. Screenshot your current DNS records (for rollback reference).
2. Remove the domain from the Pages project via the dashboard or API.
3. Delete any CNAME records pointing to pages.dev.
4. Then deploy the Worker and add the Custom Domain.

Alternatively, use the Cloudflare API to do an atomic swap (see Rollback section below) to minimize downtime window.

**Detection:** `wrangler deploy` error mentioning DNS conflict or hostname already in use.

**Source:** https://developers.cloudflare.com/workers/configuration/routing/custom-domains/

---

### Pitfall 4: Deploy Script Still Calls wrangler pages deploy

**What goes wrong:** The current package.json deploy script is `wrangler pages deploy`. Running this command after migrating the wrangler.json to Workers Static Assets format will deploy to Pages, not to Workers. The two deployment targets are separate Cloudflare products. You can silently keep deploying to the old Pages project while your Worker sits undeployed.

**Why it happens:** Pages and Workers use different wrangler subcommands. The deploy script was not updated.

**Consequences:** You think you are deploying to Workers but you are deploying to Pages. Config changes in wrangler.json that are Workers-specific have no effect.

**Prevention:** Update package.json:
```
"deploy": "astro build && wrangler deploy"
```
Also update the dev script from `wrangler pages dev` to `wrangler dev` (port changes from 8788 to 8787).

**Detection:** After running `npm run deploy`, check the Cloudflare dashboard. If a new deployment appears under "Pages" and not under "Workers & Pages > Workers", the script is wrong.

**Source:** https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/

---

### Pitfall 5: Deleting the Pages Project Too Early

**What goes wrong:** If you delete the Pages project before confirming the Worker serves your custom domain correctly, your live site goes dark. You cannot easily restore the Pages project after deletion (it requires redeployment from scratch).

**Why it happens:** The natural cleanup impulse is to delete the old project after deploying the new one. The Pages custom domain binding is what's keeping the domain live until the Worker takes over.

**Consequences:** `andre.blue` returns a Cloudflare 522 or 1000 error. No rollback path without redeploying Pages from scratch.

**Prevention:**
1. Deploy the Worker first and confirm it works at `andre-blue.workers.dev`.
2. Migrate the custom domain to the Worker.
3. Verify `andre.blue` serves correctly from the Worker.
4. Only then delete the Pages project.

Do not delete the Pages project until you have confirmed the Worker is serving the live domain.

**Source:** https://vibecodingwithfred.com/blog/pages-to-workers-migration/

---

### Pitfall 6: Cannot Delete Pages Project with 500+ Deployments

**What goes wrong:** Cloudflare blocks deletion of Pages projects that have accumulated a large number of deployments (observed at 500+). The dashboard shows an error. `wrangler pages project delete` also fails.

**Why it happens:** Cloudflare protection mechanism. Not documented prominently.

**Consequences:** The cleanup step hangs indefinitely. The old Pages project and its DNS records may remain active, creating confusion about which deployment is live.

**Prevention:** Before attempting deletion, bulk-delete old deployments via the Cloudflare API. There is no wrangler command for this; you must use raw API calls.

**Detection:** Dashboard shows an error when trying to delete the Pages project.

**Source:** https://alex.zappa.dev/blog/cloudflare-pages-to-workers-migration/

---

## Moderate Pitfalls

---

### Pitfall 7: _headers File Scope Limitation

**What goes wrong:** The `_headers` file works for pure static asset responses in Workers, but there was a period (late 2024, issue #13164 in astro repo) where it was completely ignored in Workers Beta Assets. The feature now works for static files, but headers are NOT applied to responses generated by Worker code. For a pure static Astro build this is fine, but if any Worker script logic is added later, headers need to move into the script.

**Why it happens:** Workers Static Assets serves static files through a different path than Worker script execution. The `_headers` file only applies to the static file path.

**Consequences:** Cache-control headers or custom security headers defined in `_headers` may not apply if the response route is handled by Worker code rather than the asset store.

**Prevention:** For a static-only Astro site, `_headers` works as expected. Verify headers are applied with curl after deploying. If adding any Worker script (`main` field) in the future, test that `_headers` still applies to the relevant paths.

**Source:** https://developers.cloudflare.com/workers/static-assets/headers/

---

### Pitfall 8: UI Changes Overwritten by CLI and Vice Versa

**What goes wrong:** If you configure anything in the Cloudflare dashboard (custom domains, routes, variables) and then run `wrangler deploy`, the CLI deployment may overwrite dashboard settings. The reverse is also true.

**Why it happens:** wrangler treats its configuration file as authoritative. Dashboard-only config is not persisted in wrangler.json.

**Consequences:** Settings silently disappear after the next deploy.

**Prevention:** Keep all configuration in wrangler.json. Do not mix dashboard and CLI configuration for the same Worker.

**Source:** https://benwhite.com.au/blog/pages-to-workers/

---

### Pitfall 9: Workers Only Supports Cloudflare-Managed Nameservers for Custom Domains

**What goes wrong:** Pages supported CNAME records for domains using external nameservers (Cloudflare acting as a proxy only). Workers Custom Domains require Cloudflare to manage the nameservers for the zone.

**Why it happens:** Workers Custom Domains require Cloudflare to issue certificates and create DNS records automatically. This requires nameserver authority.

**Consequences:** If the zone is not on Cloudflare nameservers, you cannot attach a Custom Domain to a Worker. Workers Routes are an alternative but have different behavior.

**Prevention:** For `andre.blue`, confirm the zone is on Cloudflare nameservers (likely already the case if Pages custom domain was working). If so, this is a non-issue.

**Source:** https://developers.cloudflare.com/workers/configuration/routing/custom-domains/

---

### Pitfall 10: compatibility_flags May Not Be Needed and Could Have Side Effects

**What goes wrong:** The current wrangler.json includes `"compatibility_flags": ["nodejs_compat"]`. For a pure static Astro site with no Worker script, no Node.js APIs are used. This flag is harmless but adds noise. If a Worker script is added later, `nodejs_compat` can change behavior for some APIs.

**Why it happens:** The flag was likely templated in by default. It is unnecessary for asset-only Workers.

**Prevention:** Remove `nodejs_compat` from `compatibility_flags` for asset-only deployments. Re-add only if a Worker script with Node.js API dependencies is added.

---

### Pitfall 11: wrangler.json Contains a Comment (Invalid JSON)

**What goes wrong:** The current wrangler.json has JavaScript-style comments (`// ...`, `/** */`). JSON does not support comments. Some tools and parsers will reject this file. wrangler specifically supports JSONC (JSON with comments) when the file is named `wrangler.jsonc`, not `wrangler.json`.

**Why it happens:** The file was generated from a template using JSONC syntax but saved as .json.

**Consequences:** Third-party tooling (linters, CI validators, some editors) may fail to parse the file. wrangler itself handles JSONC in .json files but this is not standard behavior.

**Prevention:** Either rename the file to `wrangler.jsonc`, or remove all comments. The safest approach for portability is `wrangler.jsonc`.

---

## Minor Pitfalls

---

### Pitfall 12: Local Dev Port Changed

**What goes wrong:** `wrangler pages dev` used port 8788. `wrangler dev` uses port 8787.

**Prevention:** Update any hardcoded localhost URLs in local tooling, browser bookmarks, or test configs.

---

### Pitfall 13: node_modules Not Auto-Excluded

**What goes wrong:** Pages automatically excluded node_modules, .DS_Store, and .git from uploads. Workers Static Assets does not. If your assets directory is the repo root instead of `./dist`, these directories get uploaded.

**Why it applies here:** This project sets `assets.directory` to `./dist` (the Astro build output), which does not contain node_modules. This is a non-issue for this project but matters if the directory is ever changed.

**Prevention:** Keep the assets directory pointed at the build output, not the project root. If needed, add an `.assetsignore` file in the assets directory.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| wrangler.json update | pages_build_output_dir silently ignored | Pitfall 1: replace with assets.directory |
| First wrangler deploy | Deploy script still calls pages deploy | Pitfall 4: update npm script |
| 404 page behavior | not_found_handling missing | Pitfall 2: add explicit config |
| Domain migration | DNS conflict blocks deploy | Pitfall 3: remove domain from Pages first |
| Domain migration | Deleting Pages project prematurely | Pitfall 5: validate Worker domain before deleting |
| Cleanup | 500+ deployments block project deletion | Pitfall 6: bulk-delete via API first |
| Post-migration | _headers scope if Worker script added | Pitfall 7: test headers after any script addition |

---

## Rollback Story

### Workers-Internal Rollback (Fast)

Workers tracks the 100 most recent deployments. You can roll back to any previous Worker deployment via:
- Dashboard: Workers & Pages > your worker > Deployments > three-dot menu > Rollback
- CLI: `wrangler rollback`

This rolls back the Worker code and assets. It does not touch DNS or Custom Domain bindings.

**Source:** https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/

### Full Rollback to Pages (Slow, Manual)

There is no automated rollback from Workers to Pages. If the migration breaks production:

1. Redeploy to the Pages project: `wrangler pages deploy ./dist --project-name andre-blue`
2. Manually add the custom domain back to the Pages project in the dashboard.
3. Wait for DNS propagation (usually seconds on Cloudflare proxy, but can take minutes).

**Prerequisites for this to work:** Do not delete the Pages project until you are confident the migration is stable. Keep the Pages project alive for at least 24 hours after the Workers migration completes.

**Zero-downtime approach (recommended):** Use the Cloudflare API to atomically swap the custom domain:
1. DELETE the domain from Pages via API.
2. POST a Workers route for the root domain.
3. POST a Workers route for www (if applicable).

This produces less than 5 seconds of exposure. If something breaks, reverse the three calls in reverse order to restore Pages. This requires keeping the Pages project alive.

**Source:** https://vibecodingwithfred.com/blog/pages-to-workers-migration/

---

## Sources

- Official migration guide: https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/
- Static Assets docs: https://developers.cloudflare.com/workers/static-assets/
- Custom Domains docs: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- Rollbacks docs: https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/
- SSG and 404 routing: https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/
- Headers file docs: https://developers.cloudflare.com/workers/static-assets/headers/
- Community: Pages to Workers deletion issue: https://alex.zappa.dev/blog/cloudflare-pages-to-workers-migration/
- Community: Zero-downtime domain swap: https://vibecodingwithfred.com/blog/pages-to-workers-migration/
- Community: DNS conflict gotcha: https://benwhite.com.au/blog/pages-to-workers/
- Astro issue _headers caching: https://github.com/withastro/astro/issues/13164
