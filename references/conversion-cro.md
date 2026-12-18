# Conversion and landing pages

## Principles

- **Clarity beats persuasion**: above the fold must answer *what is this, who is it for, why
  is it better, what do I do next*. [Stable as practice; effect sizes vary]
- **Friction and surprise kill conversion** more reliably than polish (Baymard's abandonment data
  is dominated by costs, forced accounts, complexity and trust).
- Treat most CRO "best practices" as **hypotheses**; strong evidence exists for checkout/form
  usability, weak evidence for colours, button wording and "the fold" myths. [Contested]

## Data points (cite edition and date)

- **Cart abandonment**: Baymard's average of 50 studies ≈ 70% (70.22%, updated Sept 2025); studies
  range ~55–84%.
- **Reasons** (Baymard survey of US shoppers, excluding "just browsing"): extra costs too high
  (~40–48% depending on edition), forced account creation (~18–26%), slow delivery (~23%),
  distrust with card details (~19%), long/complicated checkout (~17–18%). About 42–43% of
  abandoners were "just browsing" — no design fixes that.
- **Checkout length**: average ~11.3 form fields (2024; 11.8 in 2021, 12.7 in 2019) across ~5
  steps; Baymard says most sites need about **8 fields**; field count matters more than step count.
- **Guest checkout**: Baymard found 47% of benchmarked sites don't make it the most prominent option.
- **Speed**: Deloitte/Google "Milliseconds Make Millions" (2020) associated a 0.1 s mobile speed
  improvement with +8.4% retail conversions — Google-commissioned and correlational. Direction is
  consistent across studies; exact magnitudes are not. [Contested]

## Page rules

- **Hero**: specific headline (outcome for the audience), one supporting line, one primary CTA,
  proof near it (rating, client logos, a number), real image of the product/place/people.
- **CTAs**: one primary action per view; outcome labels ("Get my quote", "Book a table",
  "WhatsApp us") not "Submit"; repeat after major content blocks; secondary actions visually
  subordinate.
- **Social proof**: real, attributable reviews (name, photo or company), including some critical
  ones; numbers with sources; case studies with outcomes. Never invent testimonials (also illegal
  in many places).
- **Trust signals**: total cost early (shipping, VAT, fees), security reassurance near card
  fields, payment logos, physical address and phone, licence details (legally required in the UAE
  for online sellers), clear returns/refund policy.
- **Pricing pages**: 2–4 tiers, recommended tier highlighted, monthly/annual toggle stating the
  saving, comparison table, FAQ on cancellation/refunds, prices including VAT for consumers.
- **Lead forms**: ask only what the first contact needs (name, contact method, one qualifier);
  offer phone/WhatsApp alternatives; say what happens next and how fast.
- **Local service businesses**: click-to-call on mobile, opening hours, map, service area,
  booking integration, Google reviews.

## A/B testing done properly (Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*)

1. Pre-register hypothesis, **one primary metric**, guardrail metrics, minimum detectable effect,
   sample size and duration.
2. **Sample size** from a power calculator (α = 0.05, power 80%). Small sites rarely have traffic to
   detect 1–5% lifts → use qualitative research and fix known usability issues instead.
3. Run **whole weeks** (at least 1–2 weekly cycles).
4. **No peeking**: don't stop when it first looks significant (inflates false positives); use a
   fixed horizon or sequential methods designed for monitoring.
5. **Check sample ratio mismatch (SRM)** first: if a 50/50 split deviates with p < ~0.001, the
   experiment is broken (Fabijan et al., KDD 2019: ~6% of Microsoft experiments had SRM).
6. Run **A/A tests** to validate the setup (~5% should look "significant" by chance).
7. **Twyman's law**: surprisingly good results are usually bugs. Correct for multiple comparisons.
8. SEO-safe testing (Google): `rel="canonical"` on variant URLs, 302 for redirect tests, no cloaking,
   end tests promptly.

## Review checklist

1. Value proposition, audience, proof and one CTA visible on 360 × 640.
2. Full price visible before the final step.
3. Guest checkout default; checkout ≈ 8 fields for a simple order.
4. Trust signals beside the decision point.
5. Tests pre-registered, sized, run in whole weeks, SRM-checked.

## Tools

Funnel and form analytics (GA4, Plausible/Matomo), consented session recording (Clarity, Hotjar),
sample-size calculators, experimentation platforms with SRM checks (GrowthBook, Optimizely, VWO).
