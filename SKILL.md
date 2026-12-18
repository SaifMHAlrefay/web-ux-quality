---
name: web-ux-quality
description: Evidence-based quality gates for websites — UX and usability, forms and error handling, conversion and landing pages (CRO, A/B testing), accessibility (WCAG 2.2 AA), design systems and design tokens with modern CSS, performance and Core Web Vitals (LCP, INP, CLS), technical and local SEO (incl. Arabic/English hreflang and AI search), and choosing a stack (Astro, Next.js, WordPress, Webflow, Framer, Shopify). Use when building, reviewing, auditing or improving a website or landing page, when a page is slow, not converting, not ranking or not accessible, or when choosing how to build a site.
---

# Web UX Quality

Build and review websites against **fixed, checkable thresholds**, not taste. This skill
complements visual/motion design skills: they make a site memorable; this one makes it usable,
accessible, fast, findable and convertible. Run both.

## The gates (a site isn't done until these pass)

| Gate | Threshold | Detail |
|---|---|---|
| **Usability** | First-time visitor can say what the site offers and the next step within ~5 s on a 360 × 640 phone; forms pass the empty-submit test | `references/ux-usability.md` |
| **Accessibility** | WCAG 2.2 AA: 4.5:1 text contrast (3:1 large text/UI), visible unobscured focus, 24 × 24 CSS px minimum targets (design 44–48 px), keyboard-operable, labelled forms, `lang`/`dir` set, reduced motion respected | `references/accessibility-wcag22.md` |
| **Performance** | Core Web Vitals at the 75th percentile of real users, mobile and desktop separately: **LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1** | `references/performance-cwv.md` |
| **SEO** | Indexable, server-rendered key content, unique titles/H1s, valid structured data matching visible content, reciprocal hreflang for bilingual sites, Search Console set up | `references/seo.md` |
| **Conversion** | One primary CTA per view, full price (incl. VAT/fees) before the last step, guest checkout, ~8 checkout fields, trust signals at the decision point | `references/conversion-cro.md` |
| **System** | Components use semantic tokens only; dark mode by remapping tokens; fallbacks for newly-Baseline CSS | `references/design-systems-css.md` |

## Workflow

**Building**: choose the stack (`stack-choice.md`) → tokens and components (`design-systems-css.md`)
→ content and IA (`ux-usability.md`) → build with semantic HTML → run every gate in the table
→ fix → launch checklist (end of this file).

**Reviewing/auditing** a site: test on a real phone first; run PageSpeed Insights (field data),
axe/Lighthouse, a keyboard-only pass, the empty-form test and a crawl; then report:

```
Summary: what the site is for, who it serves, top 3 problems by business impact
Gate results: Usability / Accessibility / Performance / SEO / Conversion — pass/fail with evidence
Fixes: [priority: launch-blocking | this week | later] problem → fix → how to verify
```

## Evidence discipline

- Prefer primary sources: WCAG/W3C, web.dev/Chrome, Google Search Central, Baymard, NN/g, GOV.UK.
- Label claims: **[Stable]** settled; **[Changing]** likely to change within a year;
  **[Contested]** weak or disputed evidence. Most "CRO best practices" (button colours, fold
  myths) are hypotheses; checkout/form usability evidence is strong.
- APCA and WCAG 3 are **not** compliance targets (WCAG 3 is still a Working Draft in late 2026).
- Google says AI Overviews/AI Mode need no special optimisation beyond normal SEO; treat "GEO/AEO
  tricks" and `llms.txt` as unconfirmed.

## Launch checklist

1. Mobile 360 px and desktop checked with real content (longest names, both languages).
2. Keyboard-only pass; screen reader smoke test (NVDA or VoiceOver); 200% zoom; reduced motion on.
3. Field or lab CWV good; hero image not lazy-loaded and `fetchpriority="high"`; all media dimensioned.
4. Forms: labels, `autocomplete`, error summary, fields preserved on error, spam protection.
5. Titles, descriptions, canonical, sitemap, robots, structured data validated; 404 page; redirects.
6. Analytics and consent (no non-essential tracking before consent); privacy page.
7. Security headers and HTTPS (see the security skill if installed); backups; uptime monitor.
8. Legal pages and business details required by local law (for the UAE see the website-business
   skill if installed).
