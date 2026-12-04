# Final Recommendation v2 — New SIH 2026 Problem Statement

Supersedes `03_FINAL_RECOMMENDATION.md` after the user rejected all 3 original finalists: they read
as "prediction software" or enterprise/industrial-jargon-heavy systems, not something an ordinary
person directly uses. A sports-domain pick was also explicitly rejected as a near-copy of SIH
2025's winning team (Antardrishti, PS SIH25073, an AI sports-talent-assessment app for BITS
Pilani/Scaler School, sponsored by the Ministry of Youth Affairs & Sports — which has no
equivalent problem statement in the 2026 list at all).

## New criteria applied (round 4 + round 5)

Re-ran triage across the full 220-item list with explicit filters: software only, genuine AI/ML
core, end product used directly by an ordinary person (not a government official or industrial
domain expert), NOT primarily a prediction/forecasting/dashboard tool, NOT sports/fitness, and
avoiding the standard SIH tropes (chatbot-for-X, weather/disaster, crowd/traffic, crop-disease).
Two independent AI lenses (Codex, Antigravity — Hermes hung twice this session on both the
round-3 and round-4 calls and was dropped) converged strongly: 7 of ~10 candidates overlapped
between their independently-produced shortlists.

## The pick: SIH26090 — AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized Artisans

**Category:** Software · **Organization:** Ministry of Social Justice and Empowerment (MoSJE)

### What it actually is

A rural or marginalized artisan photographs their handmade craft on a phone and speaks a
description in their own dialect. The system auto-enhances the photos into professional
e-commerce product images (background removal/studio lighting), generates multilingual,
SEO-ready marketplace listings, suggests fair pricing, and helps the artisan list on platforms
like ONDC. This is the opposite of a prediction tool — it directly does something for the user
end to end: turns a raw phone photo into a sellable listing.

### Why this survived every filter

1. **Both independent round-4 lenses ranked it in their top 4** (Antigravity #1, Codex #4 out of
   ~10 each) — see `round4_consumer_facing/antigravity.md` and `round4_consumer_facing/codex.md`.
2. **Round 5's real web-research verification (`round4_consumer_facing/codex_verification.md`)
   gave it the only unambiguous STRONG verdict of the three finalists checked.** The other two:
   - SIH26104 (voice-cloning scam detection) — genuinely compelling but came back **RISKY**:
     real commercial competitors already exist and are well-known (Google's Android fake-call
     detection, Hiya, Pindrop, Reality Defender, Resemble AI), and a cited industry benchmark
     found common open-source detectors score barely above random (48-63%) on real-world audio
     — meaning the actual technical claim is harder to defend credibly than it first looks.
   - SIH26111 (dairy feed/silage quality via phone photo) — **VIABLE WITH CAVEATS**: real
     science problem is that a photo alone can't reliably measure protein/toxins/mycotoxins
     without lab/NIR-spectroscopy hardware, so the pitch has to be carefully scoped as visible
     defect triage, not full chemistry replacement.
3. **The problem itself is independently validated as real** — cited research (IDR, a
   development-research nonprofit) confirms Indian artisans are genuinely locked out of
   e-commerce by low digital literacy, device access, language barriers, and platform
   commissions. This isn't a hypothetical hackathon problem; it's a documented, serious gap.
4. **No exact prior-SIH match** — the closest precedents (SIH 2023's "One District One Product"
   market-linkage PS, "Dak Ghar Niryat Kendra" for small exporters; SIH 2024's India Post
   diaspora-artisan bridge) are thematically adjacent but none did AI cataloging, photo
   enhancement, or voice-note-driven multilingual listing generation — the actual technical
   core here.
5. **Easy, visual, one-glance pitch deck**: a before/after product photo, a generated listing in
   two languages, and a mock marketplace export tell the whole story in three slides — exactly
   the kind of "easy to build, good, understandable" quality the user asked for, and genuinely
   usable by a real person (an artisan), not a government office.

### The honest caveats (from `codex_verification.md`)

- The component pieces (AI photo enhancement, listing generation) are commoditized as generic
  e-commerce tools — the differentiator has to be the artisan-first, low-literacy, voice-driven
  workflow specifically, not "AI writes product descriptions."
- Don't overclaim live ONDC/GeM marketplace integration without having actually checked their
  real onboarding requirements — pitch an "integration-ready" architecture instead.
- Dynamic pricing should be framed as "price intelligence with confidence bands," not
  authoritative pricing — true pricing needs live market data this team won't have in a week.

## What to actually submit tonight

**PS Title:** AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized
Artisans
**Category:** Software
**PS Number:** SIH26090
