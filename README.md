# Web UX Quality

**Evidence-based quality gates for websites: usability, conversion, WCAG 2.2 accessibility, Core Web Vitals, SEO and stack choice.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Web design). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

## What's inside

```
web-ux-quality/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/accessibility-wcag22.md` | Accessibility — WCAG 2.2 AA |
| `references/conversion-cro.md` | Conversion and landing pages |
| `references/design-systems-css.md` | Design systems, tokens and modern CSS |
| `references/performance-cwv.md` | Performance and Core Web Vitals |
| `references/seo.md` | SEO fundamentals for small business sites |
| `references/sources.md` | Sources |
| `references/stack-choice.md` | Choosing a stack for small-business and marketing sites (2026) |
| `references/ux-usability.md` | UX and usability |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/web-ux-quality ~/.claude/skills/web-ux-quality
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/web-ux-quality .claude/skills/web-ux-quality
```

**Claude.ai / Claude desktop app**: download [`dist/web-ux-quality.skill`](dist/web-ux-quality.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Audit this landing page and tell me why it isn't converting.

> Is my site WCAG 2.2 AA? Here's the URL / code.

> My LCP is 4.2 s on mobile — what do I fix first?

> Set up hreflang for an Arabic/English site.

> Astro, WordPress or Webflow for a small clinic website?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
