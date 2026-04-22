# Codebase Structure

Personal blog site -- all source under `src/`, all output to `dist/`.

**Analysis Date:** 2026-04-22

## Directory Layout

```
andre-blue/
├── src/
│   ├── components/         # Shared Astro UI components
│   ├── content/
│   │   └── blog/           # Markdown blog posts (content collection source)
│   ├── pages/
│   │   ├── blog/           # Blog index and dynamic post route
│   │   └── rss.xml.js      # RSS feed endpoint
│   └── styles/
│       └── global.css      # Global typography and base styles
├── public/                 # Static assets served as-is
│   ├── img/                # Images referenced in blog posts
│   ├── favicon.ico         # Favicon and PWA icons
│   └── robots.txt
├── .planning/
│   └── codebase/           # GSD codebase map documents
├── astro.config.mjs        # Astro configuration (site URL, integrations)
├── wrangler.json           # Cloudflare Pages / Wrangler deploy config
├── tsconfig.json           # TypeScript config (extends astro/strict)
├── package.json            # Scripts and dependencies
└── worker-configuration.d.ts  # Cloudflare worker type shims
```

## Directory Purposes

**`src/components/`:**
- Purpose: Reusable UI fragments composed into pages
- Contains: Four `.astro` component files
- Key files:
  - `src/components/Head.astro` -- `<head>` block; accepts `title` prop
  - `src/components/Nav.astro` -- top navigation bar; embeds `Socials` with `theme="dark"`
  - `src/components/Footer.astro` -- Cloudflare Analytics beacon; no visible UI
  - `src/components/Socials.astro` -- links to email/GitHub/StackOverflow; accepts optional `theme` prop

**`src/content/blog/`:**
- Purpose: Markdown source files for all blog posts
- Contains: `.md` files, one per post
- Naming: `YYYY-MM-DD-slug-title.md` (date-prefixed kebab-case)
- Frontmatter fields required by schema: `title` (string), `pubDate` (date)
- Key files (examples):
  - `src/content/blog/2014-03-03-standing-desk-experiment.md`
  - `src/content/blog/2014-02-25-rails-girls-houston-2-0.md`

**`src/pages/`:**
- Purpose: File-based routes -- each file becomes a URL
- Contains: `.astro` pages and one `.js` endpoint
- Key files:
  - `src/pages/index.astro` -- home page at `/`
  - `src/pages/blog/index.astro` -- blog listing at `/blog/`
  - `src/pages/blog/[...slug].astro` -- individual post at `/blog/<id>/`
  - `src/pages/rss.xml.js` -- RSS feed at `/rss.xml`
  - `src/pages/404.astro` -- 404 error page

**`src/styles/`:**
- Purpose: Global CSS imported by pages
- Contains: `global.css` only
- Imported directly in each page's frontmatter (`import "../styles/global.css"`)
- `modern-normalize` is also imported per page from `node_modules`

**`public/`:**
- Purpose: Static files copied verbatim to `dist/` with no processing
- Contains: Favicons, PWA manifest, robots.txt, and `img/` for post images
- Key files:
  - `public/robots.txt`
  - `public/site.webmanifest`
  - `public/img/` -- images embedded in Markdown posts

**`dist/`:**
- Purpose: Build output; not committed to git
- Generated: Yes (by `astro build`)
- Committed: No

## Key File Roles

| File | Role |
|------|------|
| `astro.config.mjs` | Sets `site: "https://andre.blue"`, registers `@astrojs/sitemap` integration |
| `src/content.config.ts` | Declares the `blog` content collection; defines Zod schema for frontmatter |
| `src/pages/blog/[...slug].astro` | Generates one static HTML page per post via `getStaticPaths` |
| `src/pages/rss.xml.js` | Static RSS endpoint; consumes `blog` collection |
| `wrangler.json` | Cloudflare Pages deploy target; points `pages_build_output_dir` to `./dist` |
| `worker-configuration.d.ts` | TypeScript types for Cloudflare runtime environment |
| `tsconfig.json` | Strict TypeScript config; `dist/` is excluded |

## Naming Conventions

**Blog post files:**
- Pattern: `YYYY-MM-DD-kebab-case-title.md`
- Example: `2014-03-03-standing-desk-experiment.md`
- The filename (without extension) becomes the `post.id` used in URLs

**Component files:**
- Pattern: PascalCase `.astro`
- Example: `Head.astro`, `Nav.astro`, `Socials.astro`

**Page files:**
- Pattern: lowercase `.astro` or `[...param].astro` for dynamic routes
- Example: `index.astro`, `[...slug].astro`

**Style files:**
- Pattern: lowercase `global.css`
- One file only; no CSS modules or component-scoped external stylesheets (scoped styles live inside `.astro` files)

## Where to Add New Code

**New blog post:**
- Add a `.md` file to `src/content/blog/` following the `YYYY-MM-DD-slug.md` naming pattern
- Include `title` and `pubDate` frontmatter; no other fields are required
- Images go in `public/img/` and are referenced with an absolute path (`/img/filename.jpg`)

**New page (fixed route):**
- Add a `.astro` file directly under `src/pages/` or a subdirectory
- Import `Head`, `Nav` (if needed), and `Footer` from `src/components/`
- Import `src/styles/global.css` and `modern-normalize` at the top of the frontmatter

**New shared component:**
- Add a `.astro` file to `src/components/` using PascalCase naming
- Define props via `const { propName } = Astro.props` in the frontmatter block

**New static asset:**
- Drop files into `public/`; they are served at the root path with no transformation

## Special Directories

**`.planning/codebase/`:**
- Purpose: GSD codebase map documents consumed by planning and execution agents
- Generated: No (written by `/gsd-map-codebase`)
- Committed: Yes

**`dist/`:**
- Purpose: Astro build output uploaded to Cloudflare Pages
- Generated: Yes
- Committed: No (in `.gitignore`)

**`.astro/`:**
- Purpose: Astro-generated type definitions (e.g., `types.d.ts`)
- Generated: Yes (on `astro dev` or `astro build`)
- Committed: No

---

*Structure analysis: 2026-04-22*
