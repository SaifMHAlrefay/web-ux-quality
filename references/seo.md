# SEO fundamentals for small business sites

## Google's own rules (Search Central)

- **Search Essentials**: technical requirements (Googlebot not blocked, HTTP 200, indexable
  content), spam policies, and best practices (helpful, reliable, people-first content; words
  people search for in titles, headings, alt text and link text; crawlable links). [Stable]
- **AI features** (AI Overviews, AI Mode): Google's guidance says normal SEO best practices apply,
  with **no additional technical requirements**; pages must be indexed and eligible for snippets.
  Search Console reports generative-AI visibility, and site owners can control inclusion
  (`nosnippet`, `data-nosnippet`, `max-snippet`, `noindex`, and a Search Console setting).
  Secondary reports say Google's 2026 guidance states Search does not use `llms.txt` and needs no
  special schema for AI features. [Changing — revised several times in 2026]

## Technical SEO checklist

- **Crawlability**: don't block CSS/JS in robots.txt; real `<a href>` links; server- or statically
  render important content (client-only rendering is a risk).
- **Sitemaps**: only canonical, indexable, 200-status URLs with accurate `lastmod`; submit in
  Search Console.
- **Canonicals**: self-referencing `rel="canonical"`; one HTTPS host and one trailing-slash policy
  enforced with 301s.
- **Mobile-first indexing**: mobile content and structured data match desktop.
- **Titles/descriptions**: unique, descriptive `<title>` per page (~50–60 characters shown);
  unique meta descriptions (not a ranking factor, but they shape snippets).
- **Structured data (JSON-LD)**: `LocalBusiness` (or a subtype like `Restaurant`, `Dentist`),
  `Organization`, `BreadcrumbList`, genuine `Product`/`Offer`/`Review`, `Event`, `Article`. Must
  match visible content. Since August 2023 Google shows FAQ rich results only for well-known
  government and health sites and has deprecated HowTo rich results — don't promise clients FAQ
  snippets. Validate with the Rich Results Test.
- **Images**: descriptive file names and `alt`; modern formats; dimensions set.
- **Speed and CWV** are part of page experience (see `performance-cwv.md`).

## Arabic/English (hreflang) — Google's localised versions guide

- Each language version lists itself and all others, **reciprocally**, with absolute URLs.
- Codes: ISO 639-1 language + optional ISO 3166-1 region — `ar`, `en`, `ar-AE`, `en-AE`.
  Region alone (`AE`) is invalid.
- Add `x-default` for a language selector or fallback page; use one method (HTML `<link>`, HTTP
  header or sitemap).
- Google detects language from visible content, not hreflang or `lang` — translate the main content,
  not just navigation.
- Don't auto-redirect by IP or browser language (Googlebot crawls mostly from US IPs without
  `Accept-Language`); use a visible switcher.
- Separate URLs per language (`/ar/`, `/en/`), each canonical to itself — never canonical across
  languages.

```html
<link rel="alternate" hreflang="en-AE" href="https://example.ae/en/" />
<link rel="alternate" hreflang="ar-AE" href="https://example.ae/ar/" />
<link rel="alternate" hreflang="x-default" href="https://example.ae/" />
```

## Local SEO and Google Business Profile

Google says local ranking depends mainly on **relevance, distance and prominence**.
- Verify the profile; choose the most specific primary category; complete hours (including Ramadan
  and public-holiday hours), services, products, photos, service areas, booking links.
- **Name, address, phone identical** across website, profile and directories; NAP in the footer
  with `LocalBusiness` markup.
- Earn and respond to genuine reviews; never buy reviews or gate them (only asking happy customers).
- One page per real location or core service; avoid near-duplicate "doorway" pages.
- In the UAE, include area names people actually search (e.g. "Al Barsha", "JLT", "Business Bay")
  where truthful, in both languages.

## What's known vs speculation about AI search

- **Google-confirmed**: standard SEO applies; indexable and snippet-eligible pages; AI traffic
  counted in Search Console; opt-out controls. AI Mode uses "query fan-out" (related sub-searches),
  so pages that clearly answer specific questions can surface.
- **Unconfirmed / industry speculation**: "GEO/AEO" schema tricks, `llms.txt` as a ranking input,
  chopping content into tiny chunks, stuffed FAQ blocks, word-count formulas. Other answer engines
  (ChatGPT search, Perplexity, Copilot) use their own crawlers — allowing them in robots.txt is a
  business decision. [Contested]

## Review checklist

1. Key pages 200, in sitemap, self-canonical, indexable, server-rendered.
2. Unique titles and H1s matching search intent.
3. Valid `LocalBusiness`/`Organization` JSON-LD matching visible NAP.
4. Reciprocal hreflang with `x-default`; no IP redirects; `lang`/`dir` set; full translation.
5. Business Profile complete and consistent.
6. Search Console verified; sitemap submitted; AI-features settings reviewed.

## Common mistakes

Staging `noindex` left on after launch; every page canonical to the home page; hreflang without
return links or `ae` used as a language code; machine-translated Arabic with English leftovers;
FAQ schema stuffing; paying for "AI SEO" built on unconfirmed claims; near-duplicate location pages.

## Tools

Search Console (Page indexing, Core Web Vitals, URL Inspection, generative-AI performance), Rich
Results Test, Schema Markup Validator, Screaming Frog or Sitebulb crawlers, Business Profile
dashboard, Bing Webmaster Tools.
