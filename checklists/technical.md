# Technical SEO checklist

## Crawl
- [ ] `/robots.txt` exists, returns 200, blocks nothing important
- [ ] JS/CSS rendering resources not disallowed
- [ ] AI crawler policy deliberate (OAI-SearchBot, GPTBot, ClaudeBot, PerplexityBot, Google-Extended)
- [ ] XML sitemap: canonical, indexable, 200-status URLs only
- [ ] Sitemap submitted to GSC and Bing Webmaster Tools
- [ ] No orphan pages; key pages ≤3 clicks from home
- [ ] Crawl budget not drained by faceted/parameter URLs

## Render
- [ ] Body copy, internal links, and metadata present in raw HTML
- [ ] Mobile version has full parity with desktop (content, links, schema)
- [ ] No content gated behind user interaction

## Index
- [ ] Key pages indexed (URL Inspection / `site:`)
- [ ] `noindex` only where intended; no accidental site-wide noindex
- [ ] Self-referential canonicals on primary pages
- [ ] One host only; HTTP→HTTPS and www redirects in place
- [ ] No duplicate-content clusters competing

## Performance
- [ ] LCP ≤ 2.5s (field data)
- [ ] INP ≤ 200ms
- [ ] CLS ≤ 0.1
- [ ] Images compressed, modern format, explicit dimensions
- [ ] Hero image prioritized; below-fold lazy-loaded

## Integrity
- [ ] Valid HTTPS, no mixed content
- [ ] No 4xx/5xx in internal links
- [ ] No redirect chains or loops
- [ ] Breadcrumbs present with schema
- [ ] Pagination crawlable
- [ ] hreflang reciprocal, self-referencing, with x-default
- [ ] Scheduled re-crawl in place
