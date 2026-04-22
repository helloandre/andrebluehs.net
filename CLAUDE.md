# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev        # start dev server (localhost:4321)
npm run build      # production build to ./dist
npm run deploy     # build + deploy to Cloudflare Pages via wrangler
```

No test suite or linter is configured.

## Architecture

Personal site and blog at [andre.blue](https://andre.blue), built with Astro 5 and deployed to Cloudflare Pages.

**Content**: Blog posts live in `src/content/blog/` as Markdown files. Required frontmatter: `title` (string) and `pubDate` (date). The filename convention is `YYYY-MM-DD-slug.md`. The blog index at `/blog` auto-generates post excerpts from the first line of each post body.

**Pages**: `src/pages/index.astro` is the homepage (name + social links). `src/pages/blog/index.astro` lists all posts sorted by date. `src/pages/blog/[...slug].astro` renders individual posts using Astro's content collection `render()`. RSS feed is at `/rss.xml`.

**Styling**: `modern-normalize` for CSS reset, `src/styles/global.css` for global styles (fonts, body). Each page/component uses scoped `<style>` blocks. Typography uses Ubuntu and Ubuntu Light loaded from Google Fonts CDN.

**Deployment**: Wrangler config in `wrangler.json` points `pages_build_output_dir` at `./dist`. No environment variables or bindings are in use.
