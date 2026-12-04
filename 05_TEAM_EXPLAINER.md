# Team DRISHTI — SIH 2026 Problem Statement (send this, then submit the form)

## Submit this exactly

| Field | Value |
|---|---|
| **PS Title** | AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized Artisans |
| **Category** | Software |
| **PS Number** | SIH26090 |
| **Organization** | Ministry of Social Justice and Empowerment (MoSJE) |

Form: https://forms.gle/wihcnDGmB8vmesZS7 — deadline 8:00 PM tonight.

---

## What we're building, in one sentence

A rural artisan photographs their handmade craft and speaks a description in their own
dialect — the app turns that into a clean, professional product photo plus a ready-to-post,
multilingual marketplace listing (with a fair price suggestion), no laptop or English needed.

## Why we picked this one

- We deliberately avoided the "obvious" AI hackathon picks (chatbots, disaster prediction,
  traffic monitoring, crop-disease classifiers) — those get picked by every team by default and
  face the heaviest competition.
- Two independent AI research passes and a follow-up verification check all confirmed: this is
  a real, well-documented problem (Indian artisans are genuinely locked out of e-commerce by
  digital literacy, language, and access barriers — not a made-up hackathon prompt), it has no
  exact prior-year SIH duplicate, and it's the kind of tool a normal person actually uses
  themselves — not a prediction dashboard for a government office.
- It's also genuinely easy to demo: one before/after photo and one generated listing tells the
  whole story in a slide.

## How it actually works (so nobody freezes if a judge asks "isn't this just ChatGPT?")

**Short answer: no, and here's why —** we're chaining together specific, purpose-built free
tools instead of one generic paid API call. That's the actual technical story:

1. **Voice note → text**: an open-source speech model trained specifically on Indian regional
   languages/dialects (AI4Bharat's IndicWhisper or Vakyansh) — free, runs on our own hardware,
   and is meaningfully better on Indian dialects than a generic model like ChatGPT's, which is
   tuned mostly for major world languages.
2. **Photo → cleaned-up image**: automated background removal (`rembg`, an open-source tool)
   plus standard color/exposure correction. This runs fine on a normal CPU in seconds — no GPU,
   no cost. (Full "AI-generated studio photoshoot" would need real GPU compute we don't have;
   we're not claiming that — clean background + corrected lighting is the honest, buildable,
   still-genuinely-useful version.)
3. **Text + photo → structured listing**: our own local LLM (the same local-model setup from
   the earlier MetroMind work) turns the transcribed description into a structured, multilingual,
   SEO-ready listing — not just a paragraph, but fields ready to drop into a marketplace.

**Why this beats "just call ChatGPT":** it costs nothing per use (matters at real scale — this
is a national government program, not 10 users), it works on unreliable rural internet, it
keeps artisans' photos/voice data on infrastructure we control instead of a third-party US
company's servers, and it's a real designed pipeline judges can inspect step by step, not one
prompt.

## What NOT to overclaim in the pitch

- Don't say "AI generates professional studio photos" — say "automated background cleanup and
  lighting correction." That's the true, buildable claim.
- Don't say we have live ONDC/GeM marketplace integration — say the architecture is
  "integration-ready." We haven't verified real onboarding requirements yet.
- Don't present pricing as authoritative — frame it as "price guidance," since real pricing
  needs live market data we won't have this week.

## Cost check

Everything above is free and runs on hardware we already have (no paid API keys, no cloud
billing) — voice model, image tools, and the LLM are all open-source and self-hosted, same
pattern as the earlier MetroMind build.

---
*Full research trail (three rounds of independent AI cross-checking plus adversarial
verification) is in this folder if anyone wants the detailed reasoning:
`04_FINAL_RECOMMENDATION_v2.md`.*
