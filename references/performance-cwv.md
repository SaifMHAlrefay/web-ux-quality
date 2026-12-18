# Performance and Core Web Vitals

## Definitions (unchanged since INP replaced FID on 12 March 2024)

| Metric | Measures | Good | Needs improvement | Poor |
|---|---|---|---|---|
| **LCP** Largest Contentful Paint | Loading of the largest visible element | ≤ 2.5 s | 2.5–4.0 s | > 4.0 s |
| **INP** Interaction to Next Paint | Responsiveness across all interactions | ≤ 200 ms | 200–500 ms | > 500 ms |
| **CLS** Cumulative Layout Shift | Visual stability | ≤ 0.1 | 0.1–0.25 | > 0.25 |
Assessed at the **75th percentile of real page loads**, separately for mobile and desktop; a page
passes only if all three are good. Diagnostics (not CWV): TTFB ≤ 0.8 s, FCP ≤ 1.8 s are "good".

**State of the web** (HTTP Archive Web Almanac 2025, July 2025 CrUX data): ~48% of mobile and ~56%
of desktop origins pass all three; on mobile 62% have good LCP, 77% good INP, 81% good CLS. Pages
under 1 MB pass far more often than 5 MB+ pages. **LCP is the usual weak point.**

## Fixing LCP

LCP = TTFB + resource load delay + resource load duration + render delay. Well-optimised pages
spend roughly 40% each on TTFB and load duration and under 10% each on the two delays (web.dev).
- LCP image in the initial HTML (not a CSS background or JS-injected), **never `loading="lazy"`**,
  with `fetchpriority="high"`.
- Responsive AVIF/WebP at displayed size via `srcset`/`sizes`; no multi-image hero sliders.
- Reduce TTFB with static generation and CDN/edge caching; remove render-blocking resources;
  inline critical CSS only when the stylesheet is large; self-host fonts.
- Hero video: poster image as the LCP candidate; no autoplay background video on mobile data.

## Fixing INP

- Break up long tasks (> 50 ms); yield to the main thread (`scheduler.yield()` where supported,
  otherwise `setTimeout`/`requestAnimationFrame` chunking).
- Ship less JS: hydrate only interactive islands; remove unused libraries; defer non-critical scripts.
- Give immediate visual feedback on input, then do heavy work; debounce expensive handlers.
- Audit third-party tags (chat widgets, A/B tools, tag managers); keep the DOM small.

## Fixing CLS

- `width`/`height` or `aspect-ratio` on images, video, iframes, ads; reserve space for embeds and
  banners; never insert content above existing content except on user action.
- Fonts: `font-display: swap` with metrics-matched fallbacks (`size-adjust`, `ascent-override`) or
  `optional`.
- Animate `transform`/`opacity` only; keep pages bfcache-eligible (no `unload` handlers).

## Assets, caching, third parties

- **Fonts**: WOFF2; subset Arabic and Latin separately via `unicode-range`; preload at most 1–2;
  limit weights (variable fonts help).
- **JavaScript budget**: under ~150–200 KB compressed for a marketing page is a common practitioner
  target (not a standard); `defer`/modules; prefer platform features (popover, dialog, anchor
  positioning) over libraries.
- **Caching/CDN**: fingerprinted assets with `Cache-Control: public, max-age=31536000, immutable`;
  short-TTL or `stale-while-revalidate` for HTML; HTTP/2 or 3; Brotli; check the CDN has
  Middle East points of presence for UAE audiences.
- **Third parties**: inventory every tag; load consent-dependent tags after consent; use facades for
  YouTube, maps and chat until interaction.
- **Speculation Rules API** (Chromium) to prerender likely next pages — progressive enhancement.
- **Budgets per template**, enforced in CI (Lighthouse CI): page weight, JS bytes, third-party count,
  lab LCP/TBT.

## Lab vs field

Google uses **field** data (CrUX/RUM). Lighthouse is for debugging; it uses Total Blocking Time as a
proxy because it can't measure INP — a Lighthouse 100 can still fail field INP. Use the `web-vitals`
library to collect real-user data from your own visitors.

## Review checklist

1. Field data (PSI/CrUX/Search Console), mobile and desktop, all three good at p75.
2. LCP element in HTML, not lazy, `fetchpriority="high"`, right size and format.
3. Long tasks on interaction; third parties audited.
4. All media dimensioned; no late-injected banners.
5. Fonts subset, ≤ 2 preloads; immutable caching on a CDN.
6. Budgets in CI.

## Tools

PageSpeed Insights, CrUX dashboard/API, Search Console Core Web Vitals report, Lighthouse, Chrome
DevTools Performance panel (live LCP/INP/CLS), WebPageTest, `web-vitals` library.
