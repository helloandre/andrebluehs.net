# Architecture: GitHub Actions CI/CD for Cloudflare Workers Static Assets

**Project:** andre-blue (Astro 5 static site at andre.blue)
**Researched:** 2026-04-22
**Confidence:** HIGH (verified against official Cloudflare docs + Context7 wrangler-action source)

---

## Current State vs Target State

**Current:** Cloudflare Pages with built-in CI (dashboard-configured, no repo workflow file)
**Target:** Workers Static Assets + GitHub Actions workflow replacing Pages CI

**Key config change required in wrangler.json:**

Replace the Pages-specific key:
```json
"pages_build_output_dir": "./dist"
```

With the Workers Static Assets key:
```json
"assets": {
  "directory": "./dist"
}
```

The `main` key is optional for assets-only Workers (no Worker script needed for a pure static site).
`compatibility_date` is mandatory and already present in the current config.

**Final wrangler.json for pure static Workers:**
```json
{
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

---

## wrangler-action: Current Version

**Latest release:** `v3.15.0` (released 2025-04-15)
**Canonical reference tag:** `cloudflare/wrangler-action@v3`

The `v3` floating tag tracks the latest `v3.x.x`. Using `@v3` is the official recommendation
and what Cloudflare's own docs show. For stricter supply-chain security, pin to the exact
tag `@v3.15.0`. SHA pinning (full commit hash) is the most secure but requires manual updates.

---

## Required Secrets

Configure both in GitHub repository Settings > Secrets and variables > Actions:

| Secret name | Where to get it | Required? |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare dashboard > My Profile > API Tokens | YES |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare dashboard > right sidebar on Workers & Pages overview | YES |
| `GITHUB_TOKEN` | Auto-provided by GitHub Actions | Only for GitHub Deployments integration |

**API Token permissions required:**
- Account: `Workers Scripts:Edit`
- Zone (optional, for custom domain routing): `Zone:Read`
- The "Edit Cloudflare Workers" template in the API token creator covers the minimum.

---

## Build Step Responsibility

**wrangler-action does NOT run `astro build` automatically.** It only runs Wrangler CLI
commands. The build step must be an explicit `run:` step before the action, or handled via
`preCommands` input.

The recommended approach is a separate explicit step (clearer logs, better caching):

```yaml
- name: Install dependencies
  run: npm ci

- name: Build
  run: npm run build

- name: Deploy
  uses: cloudflare/wrangler-action@v3
  with:
    apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

Alternatively, `preCommands` runs shell commands before the Wrangler command inside the
action step, but this makes caching harder and logs less readable.

---

## Production Deploy Workflow

For Workers Static Assets, `wrangler deploy` is the correct command (not `wrangler pages deploy`).
The action runs `wrangler deploy` by default when no `command:` input is specified.

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Deploy
    permissions:
      contents: read
      deployments: write
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Deploy to Cloudflare Workers
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          gitHubToken: ${{ secrets.GITHUB_TOKEN }}
```

The `gitHubToken` input is optional but enables GitHub Deployments status integration
(shows deployment status badges on commits/PRs in the GitHub UI).

**No `command:` input needed** -- the default behavior runs `wrangler deploy`, which reads
`wrangler.json` from the repo root and uploads the `assets.directory` contents.

---

## PR Preview Deployments

**Situation:** Workers Static Assets does NOT have the same automatic per-PR preview URL
system as Cloudflare Pages. This is the primary feature gap in the migration.

**What Workers offers instead:**

### Option A: wrangler versions upload (per-version preview URLs)
Every `wrangler versions upload` creates a unique versioned URL:
`<VERSION_PREFIX>-<WORKER_NAME>.<SUBDOMAIN>.workers.dev`

This is per-upload (not per-branch). The URL can be posted as a PR comment.

```yaml
name: Preview

on:
  pull_request:

jobs:
  preview:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload preview version
        id: preview
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: versions upload

      - name: Comment preview URL on PR
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `Preview deployed: ${{ steps.preview.outputs.deployment-url }}`
            })
```

Note: `wrangler versions upload` uploads a new version but does NOT promote it to production
traffic. It creates a preview-only URL.

### Option B: Named preview aliases (persistent per-branch URL)
`wrangler versions upload --preview-alias <branch-name>` creates a stable alias URL for a
branch. Requires Workers Paid plan for aliases beyond the default.

### Option C: Accept the gap (simplest)
For a personal blog, PR previews are a "nice to have." A simpler workflow is to deploy
main-only and review locally with `astro dev`. This eliminates workflow complexity entirely.

**Recommendation for andre.blue:** Start with Option C (main-only deploy). Add Option A
later if preview URLs become useful. This is a personal site with no collaborators.

---

## Complete Recommended Workflow (Production-Only)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Deploy
    permissions:
      contents: read
      deployments: write
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Deploy to Cloudflare Workers
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          gitHubToken: ${{ secrets.GITHUB_TOKEN }}
```

**Node version:** `lts/*` resolves to Node 22 as of April 2026. Astro 5 requires Node 18+.
**`cache: npm`** on setup-node caches `~/.npm` based on `package-lock.json`, speeding up
subsequent runs.

---

## Wrangler Version Pinning

The action installs Wrangler from npm. By default it uses the version bundled with the
action. To use the version from your repo's `package.json` (currently `^3.107.2`), add:

```yaml
wranglerVersion: ""   # empty string = skip action's Wrangler, use project's
```

Or pin to a specific wrangler version:
```yaml
wranglerVersion: "3"   # latest 3.x
wranglerVersion: "4"   # latest 4.x (if upgrading)
```

**Recommendation:** Omit `wranglerVersion` to let the action use its bundled version, which
is tested for compatibility. Only override if you have a specific reason.

---

## Disabling Pages CI Before Enabling This Workflow

When this workflow is live, disable the Cloudflare Pages build to avoid double-deploys:
1. Cloudflare dashboard > Pages > your project > Settings > Builds & deployments
2. Set "Branch control" to pause or disable automatic deployments
3. Or delete the Pages project entirely after the Workers project is confirmed working

Do NOT delete Pages until DNS/routes are confirmed pointing to the Worker.

---

## Sources

- [cloudflare/wrangler-action README (Context7)](https://github.com/cloudflare/wrangler-action/blob/main/README.md) -- HIGH confidence
- [GitHub Actions - Cloudflare Workers docs](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) -- HIGH confidence
- [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/) -- HIGH confidence
- [Workers Preview URLs](https://developers.cloudflare.com/workers/configuration/previews/) -- HIGH confidence
- [Wrangler configuration: assets](https://developers.cloudflare.com/workers/wrangler/configuration/#assets) -- HIGH confidence
- [Deploy to Cloudflare Workers with Wrangler - GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-cloudflare-workers-with-wrangler) -- HIGH confidence
