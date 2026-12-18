# Accessibility — WCAG 2.2 AA

## Status (December 2026)

- **WCAG 2.2** became a W3C Recommendation on 5 October 2023; it is backwards compatible (meeting
  2.2 also meets 2.1 and 2.0). Level AA is the target referenced by laws and procurement. [Stable]
- **WCAG 3.0** is a Working Draft (drafts in March and September 2026, provisions still
  "Developing"); a finished standard is years away and no law references it. [Changing]
- **APCA** is not part of any W3C standard or the current WCAG 3 draft; use WCAG 2 ratios for
  compliance and APCA only as an extra readability check. [Contested]
- Automated tools find only part of the problems (Deque's study of 2,000+ audits: ~57% of issues
  by count, and none of some criteria such as 1.4.11 non-text contrast) — manual testing is mandatory.
- "Accessibility overlay" widgets do not deliver conformance and can create new barriers.

## What WCAG 2.2 added to 2.1 (and removed)

| SC | Name | Level | Rule in practice |
|---|---|---|---|
| 2.4.11 | Focus Not Obscured (Minimum) | AA | Focused element not entirely hidden by sticky headers, cookie banners, chat widgets |
| 2.4.12 | Focus Not Obscured (Enhanced) | AAA | No part hidden |
| 2.4.13 | Focus Appearance | AAA | Focus indicator meets size and contrast minimums |
| 2.5.7 | Dragging Movements | AA | Every drag action has a single-pointer alternative |
| 2.5.8 | Target Size (Minimum) | AA | ≥ 24 × 24 CSS px or sufficient spacing |
| 3.2.6 | Consistent Help | A | Help mechanisms in the same relative order across pages |
| 3.3.7 | Redundant Entry | A | Don't make users re-enter information already provided in the process |
| 3.3.8 | Accessible Authentication (Minimum) | AA | No cognitive-function test (puzzles, memorising) without an alternative; allow paste and password managers |
| 3.3.9 | Accessible Authentication (Enhanced) | AAA | Stricter version |
4.1.1 Parsing was removed as obsolete. AA in 2.2 = 55 success criteria.

## Core rules with thresholds

- **Contrast** (1.4.3, 1.4.11): 4.5:1 normal text; 3:1 large text (≥ 24 px, or ≥ 18.66 px bold);
  3:1 for UI component boundaries, focus indicators, icons and meaningful graphics.
- **Resize and reflow**: usable at 200% zoom (1.4.4); no horizontal scrolling at 320 CSS px width
  (1.4.10); supports user text-spacing overrides (1.4.12). Never disable pinch zoom.
- **Keyboard** (2.1.1, 2.4.3, 2.4.7, 2.4.1): everything operable by keyboard in logical order with
  visible focus (`:focus-visible`; never `outline: none` without a replacement); skip link to main.
- **Focus management**: modals move focus in, keep it inside, return it to the trigger on close —
  native `<dialog>` with `showModal()` handles inertness and Esc; on SPA route changes move focus
  to the new H1 or announce the change.
- **Motion** (2.2.2, 2.3.1, 2.3.3): auto-moving content > 5 s needs pause; no flashing > 3 per second;
  respect `prefers-reduced-motion` for parallax, scroll effects and view transitions.
- **Forms**: `<label for>`, `<fieldset>`/`<legend>` for groups, errors linked with
  `aria-describedby`, error text (3.3.1, 3.3.3), `autocomplete` (1.3.5).
- **Media**: captions for prerecorded video (1.2.2), audio description or alternative (1.2.3/1.2.5),
  transcripts; no autoplaying audio > 3 s without controls (1.4.2).
- **Images**: meaningful `alt`; `alt=""` for decoration; complex images described nearby.
- **Language**: `lang` on `<html>` and on inline passages in another language (3.1.1, 3.1.2) —
  critical for Arabic/English pages; plus `dir="rtl"` for Arabic.
- **Semantics**: native HTML first (`<button>`, `<a href>`, `<nav>`, `<main>`, `<dialog>`,
  `<details>`); first rule of ARIA — don't use ARIA when HTML does the job; headings in order;
  landmarks present.

## Manual test procedure (per page template)

1. Keyboard only: tab order, visible focus, no traps, focus never hidden under sticky UI, skip link.
2. 200% zoom and 320 px width: no loss of content, no horizontal scroll.
3. Screen readers: NVDA (Windows), VoiceOver (macOS/iOS), TalkBack (Android) — headings, landmarks,
   labels, error announcements, button names, live updates.
4. Contrast of all text and states (hover, focus, disabled is exempt but should stay legible).
5. OS reduced-motion on: motion reduced.
6. Touch targets on a phone; drag alternatives.
7. Automated scans (axe DevTools, WAVE, Lighthouse, Accessibility Insights) for the easy failures.

## Common failures

Divs as buttons; unnamed icon buttons; removed focus outlines; cookie banners or chat bubbles
covering focused elements (a 2.2 AA failure); CAPTCHA puzzles and paste-blocking on passwords
(3.3.8); low-contrast placeholder text; auto-advancing carousels; missing `lang`/`dir` on Arabic;
mirrored layouts with broken reading order.

## Legal context

Many jurisdictions require WCAG 2.x AA for public sector and increasingly private sites (EU
European Accessibility Act applies from June 2025 to many consumer products/services; US ADA case
law; UAE federal government digital standards). Treat AA as the default for all client work.
