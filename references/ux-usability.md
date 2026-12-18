# UX and usability

## Principles

- **Nielsen's 10 heuristics** [Stable] — the review frame: visibility of system status; match
  with the real world; user control and freedom; consistency and standards; error prevention;
  recognition rather than recall; flexibility and efficiency; aesthetic and minimalist design;
  help users recognise, diagnose and recover from errors; help and documentation.
- **Krug, *Don't Make Me Think***: people scan, satisfice and muddle through; pages should be
  self-evident.
- **Prevent errors before handling them** (GOV.UK): accept data in many reasonable formats
  (spaces in phone numbers, names with apostrophes and diacritics, Arabic and Latin input).

## Rules with numbers

- **Touch targets**: WCAG 2.2 SC 2.5.8 floor 24 × 24 CSS px (or spacing so a 24 px circle around
  each target doesn't overlap another); inline text links exempt. Design primary actions at
  44–48 px (Apple 44 pt, Material 48 dp).
- **Forms** (GOV.UK, Baymard, NN/g):
  - Visible labels above fields; never placeholder-as-label.
  - Single "Full name" field where possible (Baymard saw few problems with it versus split fields).
  - Hide "Address line 2" and billing address behind toggles (default billing = shipping).
  - Correct `autocomplete` tokens (also WCAG 1.3.5), `type="email"`/`tel`, `inputmode="numeric"`.
  - Mark optional fields rather than required ones when most are required (GOV.UK practice).
  - Don't validate on every keystroke; validate on submit (and on blur for format hints only).
  - Never clear fields on error.
- **Errors** (GOV.UK Design System):
  - Error summary at the top, linked to each field, with focus moved to it — even for one error.
  - Same message beside the field, with a visually hidden "Error:" prefix; prefix the page title
    with "Error: ".
  - Write errors as instructions: "Enter an email address in the correct format, like
    name@example.com". Avoid "invalid", "sorry", "please".
  - Never use colour alone (WCAG 1.4.1).
- **States**: design empty (why + next action), loading (skeleton for short waits; progress with
  estimate for long), error (what happened, what to do, retry) and success states for every
  dynamic component.
- **Navigation**: hidden hamburger menus reduce discoverability (NN/g) — expose the 2–4 most
  important destinations directly on mobile; descriptive labels over clever ones; card sorting
  and tree testing for bigger sites.
- **Scannability**: one H1; front-loaded headings and link text; short paragraphs; lists;
  meaningful link text (not "click here"). NN/g eye-tracking: F- and layer-cake scanning.
- **Cognitive load**: fewer choices per screen; chunk long processes with progress indication;
  WCAG 2.2 SC 3.3.7 Redundant Entry — don't make users re-enter info already given.
- **Consistent help**: contact/chat/FAQ in the same relative place on every page (WCAG 3.2.6).
- **Contact for local businesses**: tap-to-call `tel:` links, WhatsApp link where the audience
  expects it, map link, opening hours visible.

## Dark patterns to avoid (also legal risk)

Confirm-shaming, pre-ticked marketing consent, costs revealed only at checkout, forced account
creation, hard-to-cancel flows, fake urgency timers, disguised ads. Consumer-protection laws
increasingly ban these (e.g. UAE Federal Decree-Law 14 of 2023 requires marketing opt-in choice
and no undisclosed fees; EU Digital Services Act; US FTC actions).

## Review checklist

1. 5-second test passes on a phone.
2. All inputs: visible label, correct `autocomplete`, right keyboard.
3. Empty-form submit → focused, linked error summary + inline errors, input preserved.
4. Empty/loading/error/success states exist for every dynamic component.
5. Targets ≥ 24 × 24 px (primary ≥ 44 px).
6. Help in a consistent place.
7. No pre-ticked consent, fake timers or last-step costs.

## Testing methods

Five users find most usability problems in a round (NN/g) — run several small rounds rather than
one big one. Unmoderated tests (Maze, Lyssna) for quick checks; tree testing and card sorting
for navigation; session recordings (with consent) and form analytics for drop-off points;
always test on real phones.
