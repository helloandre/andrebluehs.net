# Coding Conventions

Astro-based personal site with scoped component styles, no linter configured, and strict TypeScript via Astro's built-in tsconfig.

**Analysis Date:** 2026-04-22

## Code Style

**Formatting:**
- No Prettier or ESLint config present. No `.eslintrc*`, `.prettierrc*`, or `biome.json` detected.
- Indentation: 2 spaces in `.astro` files; tabs in `src/styles/global.css` (inconsistency between files).
- Trailing newlines: present in all source files.

**TypeScript:**
- Extends `astro/tsconfigs/strict` via `tsconfig.json`.
- `strictNullChecks: true` explicitly set.
- `// @ts-expect-error` used in `src/components/Socials.astro` to suppress a DOM type error (one known suppression).
- Type aliases imported with `import type` where applicable: `import type { CollectionEntry } from "astro:content"` in `src/pages/blog/[...slug].astro`.

## Naming Conventions

**Files:**
- Components: PascalCase `.astro` files in `src/components/` (e.g., `Head.astro`, `Nav.astro`, `Footer.astro`, `Socials.astro`).
- Pages: kebab-case or bracket notation in `src/pages/` (e.g., `index.astro`, `[...slug].astro`).
- Blog content: `YYYY-MM-DD-slug-name.md` in `src/content/blog/`.
- Config files: camelCase or dot-prefixed (e.g., `astro.config.mjs`, `content.config.ts`).

**CSS classes and IDs:**
- Classes: camelCase for semantic sections (e.g., `.nav`, `.name`, `.socials`, `.social`).
- IDs: camelCase used in page-level layout sections (e.g., `#container`, `#center`, `#post`, `#sub-header`, `#rss`, `#posts`).
- Mix of class selectors (in components) and ID selectors (in pages) -- no strict rule enforced.

**Variables:**
- camelCase for JS/TS variables and props (e.g., `textColor`, `smallSize`, `smallPadding`, `smallDisplay`).
- Props destructured directly from `Astro.props` using `const { propName } = Astro.props`.

## CSS Approach

**Scoped styles (primary):**
- Every component with visual output uses a `<style>` block inside the `.astro` file. Astro scopes these automatically.
- Examples: `src/components/Nav.astro`, `src/components/Socials.astro`, `src/pages/index.astro`, `src/pages/blog/index.astro`, `src/pages/blog/[...slug].astro`.

**Global styles:**
- `src/styles/global.css` defines base reset-level rules: `body`, `a`, `html`, `#container`, and custom `@font-face` declarations for Ubuntu fonts loaded from Google's CDN.
- `modern-normalize` (v3) is imported as a CSS reset in page-level frontmatter: `import "modern-normalize/modern-normalize.css"`.

**CSS custom properties via `define:vars`:**
- `src/components/Socials.astro` uses Astro's `define:vars` directive to pass computed JS values into scoped CSS: `<style define:vars={{ textColor, smallSize, smallDisplay, smallPadding }}>`.
- This is the pattern for theme-dependent or prop-driven styles.

**Responsive design:**
- Media queries present in every component and page with visual layout.
- Breakpoints used: `max-width: 480px` (mobile), `max-width: 768px` (tablet), `max-width: 1220px` (wide tablet).
- All breakpoints use `max-width` (mobile-last approach).

## Component Patterns

**Props:**
- Props accessed via `const { propName } = Astro.props` at the top of the frontmatter block.
- No explicit `Props` interface defined in components (only in `src/pages/blog/[...slug].astro` which uses `CollectionEntry<"blog">` as `type Props`).
- Optional props handled with inline ternaries (see `Socials.astro`).

**Composition:**
- Pages import and use components directly; no layout files or `<slot>` abstractions.
- `Head.astro` is a fragment (returns only `<head>`, not a full document) -- used as a component, not a layout.
- `Footer.astro` has no frontmatter block (no `---` fences) because it has no props or imports.

**No layouts directory:**
- Pages duplicate the full `<!doctype html>...<body>` shell. There is no `src/layouts/` directory.

## Import Ordering

Observed order in frontmatter (from `src/pages/blog/index.astro` and `src/pages/blog/[...slug].astro`):

1. CSS imports (`import "modern-normalize/..."`, `import "../../styles/global.css"`)
2. Type imports (`import type { ... } from "astro:content"`)
3. Astro component imports (`import Head from "..."`, `import Nav from "..."`, etc.)
4. Framework/content imports (`import { getCollection } from "astro:content"`)

Note: CSS import order is inconsistent between `blog/index.astro` (normalize first, then global) and `blog/[...slug].astro` (global first, then normalize). No enforced rule.

## Frontmatter Conventions (Markdown)

Blog posts in `src/content/blog/` use this frontmatter schema (enforced by `src/content.config.ts`):

```yaml
---
title: string        # required, human-readable post title
pubDate: "YYYY-MM-DD"  # required, coerced to Date by Zod
slug: string         # present in existing posts but NOT in schema -- ignored by content layer
---
```

The `slug` field appears in existing `.md` files but is not part of the Zod schema in `src/content.config.ts`. Post IDs are derived from filenames, not the `slug` frontmatter field.

## Content Collection

- Defined in `src/content.config.ts` using `astro/loaders` glob loader.
- Schema validated with Zod: `z.object({ title: z.string(), pubDate: z.coerce.date() })`.
- Collection name: `blog`.

---

*Convention analysis: 2026-04-22*
