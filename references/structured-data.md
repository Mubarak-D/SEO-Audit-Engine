# Pillar 4 — Structured data, ecommerce, local

## Rules
- JSON-LD in a `<script type="application/ld+json">` block.
- Markup must match **visible** page content. Prices, ratings, stock, and
  availability in schema must be on the page and true. Mismatch gets the markup
  ignored or the site penalized.
- Only mark up what Google supports for the page type. Ready-made blocks live in
  `../schemas/`.
- Validate every change: Rich Results Test + Schema Markup Validator, then the
  GSC Enhancements reports for field-level errors.
- FAQ and HowTo rich results are largely retired in Google search — keep the
  visible FAQ content (it still helps retrieval and users), do not expect rich
  results from the markup.

## Common types
| Page | Schema |
|---|---|
| Product / PDP | `Product` + `Offer` (+ `AggregateRating` only if reviews are visible) |
| Category | `BreadcrumbList` (+ `ItemList` where appropriate) |
| Article / guide | `Article` with `author`, `datePublished`, `dateModified` |
| Local business | `LocalBusiness` (or a subtype) with NAP, hours, geo |
| Every page in a hierarchy | `BreadcrumbList` |
| Brand / homepage | `Organization` with `sameAs` profile links |

## Ecommerce
- 1:1 parity between JSON-LD, visible on-page price/stock, and the Merchant
  Center feed. Drift causes feed disapprovals and lost free listings.
- Product images: multiple angles, high resolution, clean background, descriptive
  filenames, modern format.
- Unique, substantive descriptions — not the manufacturer's copy pasted across
  every retailer.
- Variants: one canonical product URL, variants as parameters or child URLs with
  correct canonicals. Do not let filter combinations become indexable pages.
- Out-of-stock and discontinued products: keep the URL with `availability`
  updated, or 301 to the closest live equivalent. Never 404 a page with links.

## Local
- Google Business Profile: complete, correct category, hours, photos, products,
  and active review responses.
- **NAP consistency** — identical name, address, phone across the site, GBP, and
  every directory. Inconsistency is the most common cause of weak local
  visibility.
- `LocalBusiness` schema matching GBP exactly.
- A real page per location, with unique local content, embedded map, and
  location-specific service detail.
- Reviews are a trust layer for both the local pack and AI answers. Solicit them
  legitimately; never fabricate, gate, or buy them.

## E-E-A-T signals on the page
Named authors with real credentials and populated bio pages, publish and updated
dates, cited sources, transparent policies (returns, warranty, privacy, contact
with a physical address), certifications where the category expects them
(YMYL categories especially), and original evidence — your own data, photos,
tests, and screenshots.
