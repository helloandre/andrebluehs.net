# Technology Stack: Cloudflare Workers Static Assets Migration

**Project:** andre-blue (Astro 5 static site)
**Researched:** 2026-04-22
**Confidence:** HIGH (verified against official Cloudflare and Astro docs)

## The Core Change

`pages_build_output_dir` (Pages-specific) is replaced by `assets.directory` (Workers).

These are completely different config keys. Using the wrong one silently deploys nothing or
deploys to the wrong product. Do not mix them.

---

## Exact wrangler.json for Workers Static Assets (static-only site)

```json
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "andre-blue",
  "compatibility_date": "2025-01-29",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": "./dist"
  },
  "observability": {
    "enabled": true
  }
}
```

Key points:
- Remove `pages_build_output_dir` entirely
- Add `assets.directory` pointing to your build output (`./dist` for Astro)
- No `main` field needed for a static-only site (no Worker script)
- No `binding` field needed unless you have a Worker script that accesses assets
  programmatically via the `ASSETS` binding
- All other existing keys (`compatibility_date`, `compatibility_flags`, `observability`)
  carry over unchanged

---

## Full assets Configuration Options

| Key | Type | Default | Purpose |
|-----|------|---------|---------|
| `directory` | string | (required) | Path to built static files |
| `binding` | string | (none) | Binding name for Worker script access; omit if no Worker script |
| `html_handling` | enum | `"auto-trailing-slash"` | Trailing slash behavior |
| `not_found_handling` | enum | `"none"` | 404 behavior |
| `run_worker_first` | bool or string[] | `false` | Whether Worker runs before asset lookup |

### html_handling values
- `"auto-trailing-slash"` (default) - smart redirect behavior
- `"force-trailing-slash"` - always redirect to trailing slash
- `"drop-trailing-slash"` - always strip trailing slash
- `"none"` - no automatic redirects

### not_found_handling values
- `"none"` (default) - returns bare 404
- `"404-page"` - serves `/404.html` for unmatched routes (use this for Astro sites with a custom 404 page)
- `"single-page-application"` - serves `/index.html` for all unmatched routes (for SPAs)

**Recommendation for this site:** Add `"not_found_handling": "404-page"` since Astro generates
a `404.html` at build time.

---

## Deploy Command

| Old (Pages) | New (Workers) |
|-------------|---------------|
| `wrangler pages deploy` | `wrangler deploy` |
| `wrangler pages dev` | `wrangler dev` |

The `wrangler deploy` command (no subcommand) is the correct command for Workers Static Assets.

Update `package.json` scripts:
```json
"deploy": "astro build && wrangler deploy"
```

Note: `wrangler dev` defaults to port 8787. Cloudflare Pages dev used port 8788. Update any
local bookmarks or tooling that hardcoded the port.

---

## Minimum Wrangler Version

- Workers Static Assets `assets.directory` support: wrangler 3.x (well-established, no specific
  minimum found in docs beyond what is already in use)
- Automatic framework detection (optional config): wrangler 4.68.0+
- Current project uses wrangler `^3.107.2` which supports static assets

No wrangler upgrade is required for this migration. The existing `^3.107.2` works.

---

## Astro-Specific Notes

**Static output (no SSR):** This site uses Astro's default static output mode. No
`@astrojs/cloudflare` adapter is needed. The adapter is only required for SSR/hybrid rendering.

**Build output directory:** Astro builds to `./dist` by default. The `assets.directory`
value must match the `outDir` in `astro.config.mjs`. If `outDir` is customized, update both.

**Auto Minify warning:** Cloudflare's "Auto Minify" dashboard setting can break client-side
hydration in Astro (Astro uses islands architecture with hydration scripts). Disable Auto Minify
for HTML/JS in the Cloudflare dashboard if the site uses any interactive components.

**Custom 404:** Astro generates `dist/404.html` automatically if `src/pages/404.astro` exists.
Set `not_found_handling: "404-page"` to serve it on unmatched routes.

**.assetsignore:** Create `public/.assetsignore` to exclude files from asset upload (same
syntax as `.gitignore`). Not required but useful to exclude large files not needed at runtime.

---

## What Does NOT Change

- `compatibility_date` - keep existing value
- `compatibility_flags: ["nodejs_compat"]` - keep if needed (safe to keep even for static-only)
- `observability` - keep as-is
- `$schema` reference - keep as-is
- `name` - keep as-is
- Astro build command (`astro build`) - unchanged

---

## Sources

- [Workers Static Assets overview](https://developers.cloudflare.com/workers/static-assets/)
- [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
- [Wrangler configuration reference](https://developers.cloudflare.com/workers/wrangler/configuration/)
- [Static Assets binding/configuration](https://developers.cloudflare.com/workers/static-assets/binding/)
- [Astro on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/)
- [Deploy Astro to Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
