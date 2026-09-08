# Pillar 2 — Technical SEO

## Crawlability
- **Site architecture**: every important page reachable within ~3 clicks of the
  homepage. Hunt orphan pages (no internal links in) — they are effectively
  invisible.
- **robots.txt** at `/robots.txt`. Check it disallows nothing important and does
  not block JS/CSS needed for rendering. `Disallow` prevents crawling, **not
  indexing** — a blocked URL can still appear if others link to it. To keep a URL
  out of results use `noindex` and leave it crawlable.
- **AI crawlers**: decide deliberately per bot — `OAI-SearchBot`, `GPTBot`,
  `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `Bingbot`. Blocking
  `OAI-SearchBot` removes you from ChatGPT search surfaces.
- **XML sitemap** (`/sitemap.xml` or `/sitemap_index.xml`): only canonical,
  indexable, 200-status URLs. Submit in Google Search Console and Bing Webmaster
  Tools.
- **JS rendering**: most AI crawlers do not execute JavaScript. Critical body
  copy, internal links, and metadata must exist in the raw HTML response — use
  SSR/SSG/ISR. Google renders, but in a later phase; content behind user
  interaction may never be seen. Compare `view-source:` against the rendered DOM.

## Indexing
- Verify with `site:domain.com/path` and GSC URL Inspection.
- `noindex` belongs on: thank-you pages, PPC landers, internal search results,
  admin/login, staging, filter/sort variants.
- **Canonicals**: self-referential `<link rel="canonical">` on every primary
  page; duplicates point to the original. Canonical is a hint, not a directive —
  back it with consistent internal linking.
- One accessible host only. 301 HTTP→HTTPS and non-www→www (or the reverse).
- Faceted navigation: canonicalize to the clean category URL or block the
  parameter patterns. This is where crawl budget dies on large sites.

## Performance — Core Web Vitals
| Metric | Target | Main levers |
|---|---|---|
| LCP | ≤ 2.5s | WebP/AVIF, `fetchpriority="high"` on the hero, CDN, inline critical CSS, cut server response time |
| INP | ≤ 200ms | Break long tasks, defer non-critical JS, reduce main-thread work |
| CLS | ≤ 0.1 | Explicit `width`/`height` or aspect-ratio on media, reserve space for ads/embeds, preload fonts |

Measure field data in the GSC Core Web Vitals report; use PageSpeed Insights /
Lighthouse for lab diagnosis. Field data decides.

## Mobile
Google indexes the mobile version. **Mobile parity is mandatory** — same content,
same links, same structured data as desktop. Anything missing on mobile
effectively does not exist.

## Other required checks
- **HTTPS** everywhere, valid certificate, no mixed content.
- **Broken pages**: fix or redirect 4xx/5xx; update internal links pointing at
  them rather than relying on the redirect.
- **Redirects**: no chains, no loops. One hop.
- **Breadcrumbs** with `BreadcrumbList` schema — navigation plus link equity.
- **Pagination** over infinite scroll, or infinite scroll with crawlable
  paginated URLs behind it.
- **hreflang** for multi-language/region, including a self-reference and
  `x-default`, reciprocal across all versions.
- **Consistency across formats**: filenames, alt text, captions, metadata, URL
  slug, and body copy should all name the same entity. Drift makes a page
  ambiguous and easy for an AI system to skip.

Technical SEO is not a one-off. Re-crawl on a schedule; new issues arrive with
every deploy.
