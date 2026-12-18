# Design systems, tokens and modern CSS

## Tokens

Named design decisions shared between design tools and code, in three tiers:
- **Primitive**: raw values — `color.blue.600`, `space.4`, `radius.medium`.
- **Semantic**: purpose — `color.action.primary`, `color.text.muted`, `space.section`.
  Themes (light/dark, brands) swap semantic → primitive mappings.
- **Component**: scoped — `button.primary.background` (use sparingly).
Components reference **semantic** tokens, never primitives, so dark mode and themes work by
remapping one layer.

**DTCG format** — the W3C Design Tokens Community Group published its first stable version
**2025.10** (28 Oct 2025; Format, Color and Resolver modules). It's a Final Community Group Report:
stable for implementation but **not a W3C Recommendation**. Key rules: an object with `$value` is
a token; `$type` cascades from groups; aliases `{group.token}`; colours and dimensions are objects
(`{"colorSpace": "oklch", "components": [...], "hex": ...}`, `{"value": 16, "unit": "px"}`) rather
than plain strings as in older drafts; files `.tokens` or `.tokens.json`.
Tooling: Style Dictionary v4 reads DTCG-style tokens (full 2025.10 support arriving in v5);
Tokens Studio supports DTCG. Validate against what your build tool actually supports. [Changing]

**Figma → code**: model primitives and semantics as Figma variable collections with modes; export
DTCG JSON; transform with Style Dictionary into CSS custom properties; commit tokens and review
changes like code; keep identical names in Figma and code.

## Naming, component APIs, documentation

- Name by purpose (`color.feedback.danger`, not `red`); structure `category.property.variant.state`.
- Small composable props: `variant`, `size`, `disabled`, content slots; avoid boolean explosions.
- Document per component: purpose, when not to use, anatomy, variants, all states (hover/focus/
  active/disabled/loading/error), keyboard and ARIA notes, content guidance, code. GOV.UK's
  component pages are a model.

## Modern CSS — Baseline status (December 2026; check MDN/webstatus.dev)

| Feature | Use | Status |
|---|---|---|
| Custom properties | Token delivery, theming | Widely available [Stable] |
| Cascade layers `@layer` | reset → tokens → base → components → utilities | Widely available [Stable] |
| Container size queries | Components respond to container width | Widely available [Stable] |
| `:has()` | Parent/state selectors | Baseline [Stable] |
| CSS nesting | Authoring without preprocessors | Baseline [Stable] |
| `oklch()`, `color-mix()` | Perceptual palettes; derived hover/tint states | Baseline [Stable] |
| `light-dark()` + `color-scheme` | Dark mode from one declaration | Baseline 2024 [Stable] |
| `@starting-style`, Popover API | Entry animations; native popovers | Baseline 2024 [Stable] |
| Same-document view transitions | Animated state changes | Baseline newly available Oct 2025 [Stable] |
| Anchor positioning (core) | Tooltips/menus without JS libraries | Baseline newly available Jan 2026; some parts limited — always set `position-anchor` explicitly [Changing] |
| Scroll-driven animations | Scroll-linked effects without JS | Reported Baseline Oct 2026 [Changing] |
| Cross-document view transitions | Page transitions on multi-page sites | Chrome/Edge 126+, Safari 18.2+; Firefox reportedly shipped Dec 2026 — progressive enhancement [Changing] |
| `contrast-color()` | Auto-pick legible text colour | Not Baseline [Changing] |
"Newly available" = works in the latest version of all major browsers; "widely available" comes
~30 months later. Newly-available features need graceful fallbacks.

```css
@layer reset, tokens, base, components, utilities;
@layer tokens {
  :root {
    color-scheme: light dark;
    --surface: light-dark(oklch(99% 0.005 250), oklch(18% 0.01 250));
    --text:    light-dark(oklch(22% 0.02 250), oklch(94% 0.01 250));
    --accent:  oklch(60% 0.19 250);
    --accent-hover: color-mix(in oklch, var(--accent), black 12%);
  }
}
@layer components {
  .card { container-type: inline-size; }
  @container (min-width: 32rem) { .card__body { display: grid; grid-template-columns: 1fr 2fr; } }
}
```

## Theming and dark mode

Semantic tokens for both modes; don't invert; reduce saturation and avoid pure black/white
extremes for large surfaces; recheck every contrast pair in dark mode; default to
`prefers-color-scheme` with a persisted manual toggle; set `color-scheme` so form controls and
scrollbars follow.

## Review checklist

1. Components use only semantic/component tokens.
2. A new theme is possible by remapping semantics alone.
3. Tokens validate against the toolchain's DTCG version.
4. Contrast passes in every mode.
5. CSS organised in layers; container queries for reusable components.
6. Fallbacks for every newly-Baseline feature.
