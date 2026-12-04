# SIH26090 — Deep Research Synthesis & Solution Vision

Coordinator synthesis of three independent deep-research passes (Codex, Antigravity, Hermes),
cross-checked against each other before being trusted. Full individual reports are in this
folder (`round7_solution_design/*.md`) if you want the raw detail.

## 1. The official problem statement (cross-confirmed by 2 of 3 independent lenses, quoted verbatim)

> **Background:** The government actively supports the socio-economic upliftment of
> marginalized communities, particularly micro-entrepreneurs, artisans, and weavers.
> Financial assistance is provided to establish small-scale manufacturing and handicraft
> units. To help these beneficiaries sell their goods, market exposure is facilitated through
> periodic physical exhibitions, cluster development programs, and trade fairs (such as Shilp
> Samagam, Surajkund Mela, and Dilli Haat). While physical exhibitions provide a temporary
> boost in sales, these micro-entrepreneurs lack continuous, year-round access to broader
> digital markets. Transitioning to the digital economy is hindered by low digital literacy,
> language barriers, and a lack of technical skills required to professionally photograph,
> price, and catalog products for modern e-commerce.
>
> **Expected Solution — 3 required features:**
> 1. **AI Image Enhancer & Studio** — auto background removal, lighting correction, format to
>    e-commerce standards.
> 2. **Multilingual Auto-Cataloger** — voice notes in regional languages → translated,
>    SEO-friendly English/Hindi descriptions.
> 3. **Dynamic Pricing Assistant** — ML-suggested price from image + description + market
>    trends + raw material cost.

## 2. Why this is a genuinely bigger, more interesting problem than "an AI cataloging app"

**The real scale (using the more conservative, precisely-sourced figures — see note below):**
6.4 million handicraft artisans in India (IBEF), 31.45 lakh handloom households / 35.22 lakh
weavers (4th All India Handloom Census, via PIB), roughly 64% women. This is one of India's
largest informal-employment sectors.

**The sponsor's own program already tried this and got stuck.** MoSJE launched **TULIP**
(Traditional Artisans' Upliftment Livelihood Programme) at Shilp Samagam 2024, explicitly to
give artisans an ongoing digital storefront via ONDC and marketplace tie-ups. The problem: the
onboarding pipeline is still manual — field agents visit clusters, photograph with DSLRs, type
listings into spreadsheets, upload CSVs by hand. One artisan onboarding takes weeks. **This PS
is MoSJE asking someone to build the self-serve layer their own flagship program is missing.**
That's a much sharper pitch than "we made an AI photo tool."

**Existing platforms have real, documented failures — not hypothetical ones.** Two of the
three independent research passes separately found and cited the same investigation
(*Rest of World*, 2024, on Amazon Karigar in Kutch): artisans reported the platform treats
handmade goods like mass-produced inventory, doesn't fit their made-to-order production model,
and one seller (Shakil Khatri) had zero sales after two months despite being listed. This is a
real, citable, specific failure mode you can put on a slide — "here's a documented case of the
current approach not working, here's why, here's what we do differently."

**Why past efforts stall, synthesized across all three passes:**
- Listing ≠ selling — every platform (Amazon Karigar, GeM, ONDC, Flipkart Samarth, eSARAS,
  Indiahandmade) still requires the artisan to produce a good catalog themselves; the
  operational burden just moved from middleman to artisan.
- Made-to-order, small-batch craft production doesn't fit standard e-commerce inventory
  assumptions (fixed stock, fast fulfillment, standardized variants).
- No platform gives product-level provenance/authenticity — which matters because cheap
  machine-made fakes (Surat powerlooms, etc.) get sold online as "authentic handmade."
- The government/NGO ecosystem is fragmented — MoSJE/TULIP, PM Vishwakarma, GeM, eSARAS,
  Indiahandmade, ONDC, state boards each have different onboarding and catalog formats. A tool
  that maps one artisan's product into *many* channel formats is more valuable than one more
  isolated marketplace.

## 3. The pitch-worthy reframe

Don't pitch "an AI app that writes product listings." Pitch: **a market-linkage layer that
turns one voice note and a few rough phone photos into channel-ready listings across every
program an artisan is already eligible for** — ONDC, GeM, MoSJE's own TULIP initiative,
WhatsApp — solving the exact self-serve onboarding gap that MoSJE's own flagship program is
stuck on. This is the specific, defensible answer to "why does this matter and why hasn't it
been done" that a judge will ask.

## 4. What to actually build — grounded in what a solo builder can really do

All three passes converged on largely the same real, open-source stack, which is good
independent confirmation. One correction worth making explicit: two of the three passes
proposed heavier, GPU-hungry image-generation steps (diffusion-based relighting/studio
synthesis) — **skip that**, same reasoning as before: no GPU on hand, and it's not required by
the official PS (which asks for background removal + lighting *correction*, not AI-generated
studio photography). The lighter, CPU-friendly version is both what's actually asked for and
what's realistically buildable.

| Piece | Tool | Why |
|---|---|---|
| Background removal | `rembg` or BRIA RMBG-2.0 | Free, MIT/Apache-licensed, CPU-friendly |
| Lighting/color correction | OpenCV (classical, not ML) | Instant, no model needed |
| Voice → text (regional languages) | AI4Bharat IndicWhisper / IndicConformer | Free, trained specifically on Indian languages/dialects — the real differentiator vs. generic ASR |
| Translation | AI4Bharat IndicTrans2 | Free, covers all 22 scheduled languages |
| Listing generation | Your existing llama.cpp local LLM setup | Reuses what you already run |
| Craft-term grounding (RAG) | pgvector + BGE-M3 embeddings over a small craft-terminology/GI-tag knowledge base | This is where your actual RAG specialty plugs in cleanly — prevents the LLM from hallucinating fake GI tags or wrong material names |
| Channel export | Structured JSON matching ONDC's public Beckn protocol schema + a GeM-style CSV | Don't claim live ONDC/GeM integration — export a schema-compliant payload and say so honestly |

**Pricing assistant, the honest version:** don't pretend to predict a "correct" price. Output
a transparent floor price (materials + labor time + packaging + shipping + platform fee, so
the artisan never sells at a loss) plus a market-comparable range from similar listings. Show
the math, not a black-box number — this is both more honest and a better demo, since you can
walk a judge through exactly why a price was suggested.

## 5. What NOT to do (corrections from the individual passes)

- Don't build Kubernetes/Helm/Prometheus+Grafana/a feature-flag service/a 9-month roadmap —
  one research pass proposed this and it's enterprise-infrastructure thinking, not a solo
  hackathon build. FastAPI + Postgres + a background job queue is enough.
- Don't cite "200 million artisans" — that figure came from one pass and looks inflated
  against the other two passes' more precisely-sourced numbers (6.4 million per IBEF, ~35 lakh
  weavers per the official census). Use the smaller, better-sourced figures.
- Don't overclaim live ONDC/GeM/TULIP integration in the pitch — none of the three passes found
  public API access for TULIP specifically, and live ONDC onboarding needs a legal Seller
  Network Participant agreement you won't have this week. Pitch "schema-compliant,
  integration-ready," which is both true and still impressive.

## 6. Where your RAG specialty is the real differentiator

The craft-terminology grounding layer (regional dialect term → standardized craft taxonomy →
correct English listing, with citations back to real GI-tag/craft-council sources so the LLM
can't hallucinate a fake heritage claim) is exactly the source-cited retrieval pattern from your
MetroMind work, applied to a new domain. That's the slide where you can speak with the most
real technical depth if a judge probes — not the photo tool, not the pricing formula, this.
