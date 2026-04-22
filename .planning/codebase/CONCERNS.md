# Codebase Concerns

**Analysis Date:** 2026-04-22

A personal blog with a minimal dependency footprint; the main concerns are a broken/legacy external font CDN, a fragile excerpt extraction hack, a FeedBurner RSS redirect that may be dead, stale blog content, and a handful of minor security and correctness issues.

---

## Tech Debt

### [CRITICAL] External Font CDN from Deprecated Google URL

- Issue: `global.css` loads Ubuntu fonts from `https://themes.googleusercontent.com/static/fonts/ubuntu/v4/...`. This is an old, unofficial Google Themes CDN URL (circa 2011-2012) that is no longer maintained and returns 404. Fonts fall back to system sans-serif silently.
- Files: `src/styles/global.css` (lines 7, 17)
- Impact: The site's primary font never loads. All text renders in the system fallback font. The `font-family: Ubuntu` references in `blog/index.astro` and `[...slug].astro` are broken by extension.
- Fix approach: Self-host the Ubuntu font (download WOFF2 files to `public/fonts/`), or switch to a maintained CDN such as Google Fonts (`fonts.googleapis.com`) or Bunny Fonts.

---

### [MODERATE] Fragile Excerpt Extraction

- Issue: The blog index page generates post excerpts with a raw string split and regex:
  ```
  post.body?.split("\n")[0].replace(/\[(.*)\]\(.*\)/, "$1")
  ```
  This takes only the first line of the raw Markdown body. If the first line is a heading, YAML artifact, blank, or an image, the excerpt is garbage. It only strips one Markdown link pattern and leaves all other Markdown syntax (bold, code, etc.) as literal characters.
- Files: `src/pages/blog/index.astro` (line 37)
- Impact: Posts like `2014-02-25-rails-girls-houston-2-0.md` open with body text that works fine, but any future post starting with a heading, image, or multi-line intro will show raw Markdown as the excerpt.
- Fix approach: Use Astro's `remarkPluginFrontmatter` or a remark plugin to generate a `description` field, or add an optional `excerpt` field to the content schema in `src/content.config.ts` and fall back gracefully.

---

### [MODERATE] FeedBurner RSS Redirect

- Issue: The blog index links to `https://feeds.feedburner.com/andrebluehs` as the RSS feed. FeedBurner was deprecated by Google in 2021 and is unreliable. The site has a working native `/rss.xml` endpoint, but it is not surfaced to readers anywhere other than through the dead FeedBurner proxy.
- Files: `src/pages/blog/index.astro` (line 25)
- Impact: Readers who click the RSS link or have existing subscriptions via FeedBurner may get no feed or stale content.
- Fix approach: Replace the FeedBurner URL with `/rss.xml`. Optionally add `<link rel="alternate" type="application/rss+xml">` in `Head.astro` for autodiscovery.

---

### [MODERATE] RSS Feed Not Sorted

- Issue: `src/pages/rss.xml.js` calls `getCollection('blog')` without sorting by date. RSS readers expect items in reverse-chronological order; the order is non-deterministic as-is.
- Files: `src/pages/rss.xml.js` (line 5)
- Fix approach: Sort before mapping:
  ```js
  const posts = (await getCollection('blog')).sort(
    (a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf()
  );
  ```

---

### [MODERATE] Content Schema Ignores `slug` Frontmatter Field

- Issue: Several blog posts declare a `slug` field in frontmatter (e.g., `2010-07-29-backups-or-the-dreaded-rm-rf.md` line 4). The content schema in `src/content.config.ts` does not define a `slug` field, so Astro ignores it and uses the filename-derived `post.id` instead. The route in `[...slug].astro` uses `post.id` as the URL slug, which includes the date prefix (e.g., `/blog/2010-07-29-backups-or-the-dreaded-rm-rf/`). This is not a bug, but the frontmatter `slug` fields are dead weight and misleading.
- Files: `src/content.config.ts`, `src/content/blog/*.md`, `src/pages/blog/[...slug].astro`
- Fix approach: Either add `slug: z.string().optional()` to the schema and use it in routing, or remove the `slug` frontmatter keys from all posts.

---

### [LOW] `@ts-expect-error` Suppression in Client Script

- Issue: `src/components/Socials.astro` uses `// @ts-expect-error` to bypass TypeScript on the `getElementById` result before setting `.href`. This is a type-safety gap.
- Files: `src/components/Socials.astro` (line 24)
- Fix approach: Cast properly:
  ```ts
  const el = document.getElementById("location") as HTMLAnchorElement | null;
  if (el) el.href = "mailto:hello" + "@" + window.location.host;
  ```

---

### [LOW] `pubDate` Mismatch Between Filename and Frontmatter

- Issue: `src/content/blog/2010-07-29-backups-or-the-dreaded-rm-rf.md` has a filename date of `2010-07-29` but frontmatter `pubDate: "2010-07-09"`. The displayed and feed-published date will be July 9, not July 29.
- Files: `src/content/blog/2010-07-29-backups-or-the-dreaded-rm-rf.md` (line 3)
- Fix approach: Correct the frontmatter date to `2010-07-29` if that was the intended publish date.

---

## Security Considerations

### [MODERATE] Email Obfuscation is Client-Side Only

- Issue: `Socials.astro` assembles the email address in client-side JavaScript to avoid scrapers:
  ```js
  document.getElementById("location").href = "mailto:hello" + "@" + window.location.host;
  ```
  The obfuscation is very weak -- the pattern is trivially readable in the HTML source. It also means the email link is broken when JavaScript is disabled.
- Files: `src/components/Socials.astro` (lines 24-26)
- Impact: Low practical security improvement; no mailto link for no-JS visitors.
- Fix approach: Accept the tradeoff as-is, or use a server-side rendered mailto with a honeypot. For a static site, this is a common acceptable tradeoff.

### [LOW] StackOverflow Link Uses HTTP

- Issue: `src/components/Socials.astro` line 17 links to `http://stackoverflow.com/...` (plain HTTP). Modern browsers upgrade this, but the hardcoded URL is technically insecure.
- Files: `src/components/Socials.astro` (line 17)
- Fix approach: Change to `https://stackoverflow.com/users/50/helloandre`.

---

## Missing Functionality

### [MODERATE] No RSS Autodiscovery in `<head>`

- Issue: `src/components/Head.astro` does not include a `<link rel="alternate" type="application/rss+xml">` tag. RSS readers and browsers cannot auto-detect the feed.
- Files: `src/components/Head.astro`
- Fix approach: Add to `Head.astro`:
  ```html
  <link rel="alternate" type="application/rss+xml" title="andre bluehs" href="/rss.xml" />
  ```

### [LOW] No `pubDate` Displayed on Blog Posts

- Issue: The individual post page (`src/pages/blog/[...slug].astro`) renders only the title and content. The publish date from `post.data.pubDate` is available but not shown, making posts feel undated.
- Files: `src/pages/blog/[...slug].astro`
- Fix approach: Add a `<time>` element below the `<h1>` in the post template.

### [LOW] No `pubDate` on Blog Index List

- Issue: `src/pages/blog/index.astro` lists posts by title and excerpt only. No dates are shown, making it hard to gauge recency.
- Files: `src/pages/blog/index.astro`

### [LOW] 404 Page Has No Navigation

- Issue: `src/pages/404.astro` (referenced in git status as added) -- not read, but a common issue: 404 pages often lack nav/home links. Confirm it includes a link back to `/`.
- Files: `src/pages/404.astro`

---

## Performance Concerns

### [LOW] External Font Request to Broken CDN Adds Latency

- Issue: Even though `themes.googleusercontent.com` returns 404, the browser still makes the HTTP request, waits for the timeout or error response, and then falls back. This adds a render-blocking network round trip on first load.
- Files: `src/styles/global.css`
- Fix approach: Resolved by self-hosting fonts (see Tech Debt section above).

---

## Content Issues

### [LOW] Stale External Links in Blog Posts

- Issue: Several blog posts link to URLs that are likely dead or redirected:
  - `2012-05-10`: links to `http://www.catswhocode.com`, `http://ubuntuforums.org`, `http://mxcl.github.com/homebrew/`, and Wikibooks
  - `2010-07-29`: links to Jungle Disk (`https://www.jungledisk.com/`) -- still live but the product may have changed
  - `2014-02-25`: links to `http://railsgirls.com/houston` -- domain may be inactive
- Files: `src/content/blog/2012-05-10-converting-avi-to-mp4-with-ffmpeg.md`, `src/content/blog/2010-07-29-backups-or-the-dreaded-rm-rf.md`, `src/content/blog/2014-02-25-rails-girls-houston-2-0.md`
- Impact: Low -- these are personal blog posts, broken links are not unexpected for 10-year-old content.

---

*Concerns audit: 2026-04-22*
