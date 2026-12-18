# Choosing a stack for small-business and marketing sites (2026)

## Decision principles

- **Rendering**: static generation for content that changes rarely (fastest TTFB, cheapest, smallest
  attack surface); SSR or incremental regeneration only for personalised or constantly updated
  content; client-side SPAs are a poor default for marketing sites (INP and SEO risk).
- **Ship less JavaScript**: zero-JS-by-default frameworks make Core Web Vitals easier.
- **Choose by who maintains it**: the client's ability to edit safely often matters more than
  developer preference. Ask: who edits, how often, in which languages, with what skills?

## Options

| Option | Fits best | Strengths | Trade-offs |
|---|---|---|---|
| Plain HTML/CSS | 1–5 page brochure and landing pages | Fastest, no dependencies, free hosting | No CMS; developer needed for edits |
| **Astro** | Content-driven and bilingual marketing sites | Static-first, islands, zero JS by default, content collections, i18n routing, any UI framework | Not for app-like dashboards; needs a headless CMS for client editing |
| Next.js | Sites that are partly web apps; React teams | Huge ecosystem; SSR/SSG/ISR | Heavier JS and complexity for simple sites; best features favour Vercel-style hosting |
| SvelteKit | Interactive sites with small bundles | Light runtime, flexible rendering | Smaller ecosystem |
| WordPress | Clients who want familiar self-editing and plugins | Largest CMS ecosystem | Plugin bloat, security updates, performance depends on theme/host; needs a maintenance retainer |
| Webflow | Design-led sites edited by non-developers | Visual builder, hosting and CMS included, localisation add-on | Subscription lock-in; per-site/locale pricing; limited logic |
| Framer | Fast, polished landing/startup pages | Very fast design-to-live, good motion, hosting included | Lock-in; less control over markup, accessibility and SEO details |
| Shopify | Most small/medium e-commerce | Payments, inventory, apps, security handled | Monthly and app fees; theme constraints; check UAE payment gateways and Arabic/RTL theme quality |

## 2026 notes [Changing]

- **Astro joined Cloudflare** (16 January 2026); Astro says it remains open source (MIT) and
  deployable anywhere, with official adapters for Node, Netlify, Vercel and Cloudflare. Secondary
  sources report Astro 6 (March 2026) and Astro 7 (June 2026). Lock-in risk is low; watch the roadmap.
- Platform features (popover, dialog, anchor positioning, view transitions) now replace many UI
  libraries on any stack.

## Hosting and CMS

- Static/edge hosts: Cloudflare Pages/Workers, Netlify, Vercel, GitHub Pages (check free-tier
  commercial terms).
- Managed WordPress hosts with staging, backups and a CDN.
- Headless CMS: Sanity, Contentful, Storyblok, Payload, Strapi, Git-based Decap/TinaCMS — **verify
  RTL editing and per-locale fields** before choosing for Arabic/English work.

## Recommendations by client type

- **Rarely updated bilingual brochure site**: Astro or plain HTML + a light or Git-based CMS + CDN hosting.
- **Client insists on editing everything, wants plugins**: WordPress with a light block theme, few
  plugins, managed hosting, a retainer.
- **Design-led startup page edited by marketers**: Webflow or Framer, accepting lock-in.
- **Selling products**: Shopify unless needs are trivial.
- **Accounts/dashboards**: Next.js or SvelteKit.

## Review checklist

1. Static output and minimal JS for marketing pages?
2. Can the client edit both languages without breaking layout or accessibility?
3. Who patches it, and is that in the retainer?
4. Exit path if the vendor changes pricing?
5. Theme/template passes WCAG 2.2 AA and CWV before customisation?
