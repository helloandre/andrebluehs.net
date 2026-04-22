# andre.blue — Workers Migration

## What This Is

Personal site and blog at https://andre.blue, built with Astro 5, currently deployed on Cloudflare Pages. This project migrates the deploy target from Cloudflare Pages (legacy) to Cloudflare Workers with Static Assets — the current supported path on Cloudflare's platform. No site functionality or content changes; infrastructure only.

## Core Value

The site deploys to Workers and auto-deploys on every git push, exactly as it does today on Pages.

## Requirements

### Validated

- ✓ Site served at https://andre.blue — existing
- ✓ Homepage at / with name and social links — existing
- ✓ Blog index at /blog/ with posts sorted by date — existing
- ✓ Blog posts at /blog/<slug>/ — existing
- ✓ RSS feed at /rss.xml — existing
- ✓ Sitemap generated and served — existing
- ✓ 404 error page — existing
- ✓ Cloudflare Web Analytics on all pages — existing
- ✓ Manual deploy via `npm run deploy` (wrangler CLI) — existing

### Active

- [ ] wrangler.json migrated from Pages config to Workers Static Assets config
- [ ] Deploy command updated from `wrangler pages deploy` to `wrangler deploy` (or equivalent Workers command)
- [ ] Cloudflare Pages CI/CD replaced with Workers-compatible GitHub Actions pipeline
- [ ] All existing site functionality verified working on Workers

### Out of Scope

- New site features — this is infrastructure only
- New blog content — separate concern
- Changing the Astro build pipeline — dist/ output stays the same
- Changing site appearance or design

## Context

- Astro 5 builds a fully static site to `./dist` — the build pipeline itself doesn't change, only how `dist/` is deployed
- Current `wrangler.json` uses `pages_build_output_dir` which is the Cloudflare Pages-specific key; Workers Static Assets uses a different config shape
- Current CI/CD is Cloudflare Pages' built-in git integration (configured in Cloudflare dashboard, not a repo file); replacement will be a GitHub Actions workflow using `cloudflare/wrangler-action`
- The `nodejs_compat` compatibility flag is already set in wrangler.json and carries over to Workers

## Constraints

- **Platform**: Must stay on Cloudflare — not evaluating other hosts
- **Build**: Astro build output (static files in `dist/`) is unchanged — Workers just serves them differently
- **Wrangler**: Already a dev dependency (^3.107.2), no new tooling needed

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Workers Static Assets over Pages | Pages is legacy; Workers is the current supported path | — Pending |
| GitHub Actions for CI/CD | Pages built-in CI doesn't apply to Workers; wrangler-action is the standard replacement | — Pending |

---
*Last updated: 2026-04-22 after initialization*

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state
