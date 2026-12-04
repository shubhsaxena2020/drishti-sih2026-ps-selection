# Final Recommendation — New SIH 2026 Problem Statement

Written under a hard deadline (form due 8pm, this doc finalized ~6:40pm after the user asked to
wrap by then). Hermes's Round 3 adversarial pass on the 3 finalists did not complete in time
(15+ min with zero output, genuinely still running per task-status check, not dead — but not
worth waiting on further against the clock) — this synthesis is the coordinator's own read of
the delegated Round 1 (triage, 3 independent AIs) and Round 2 (real web research, 2 AIs)
evidence, all of which did complete and is cited below by file.

## The pick: SIH26165 — AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in Oil India's Unsafe-Act/Near-Miss Reports

**Category:** Software · **Organization:** Oil India Limited · **Theme:** Miscellaneous (safety/HSE)

### Why this one, over the other two strong finalists

Three things converged on this pick that didn't converge on anything else in the full 220-item
list:

1. **All three independent AI lenses rated it in their own top 7**, with no visibility into
   each other's answers (Codex #2, Antigravity #5, Hermes #7 — see `02_round1_synthesis.md`).
   That's real independent agreement, not one model's idiosyncrasy.
2. **Round 2's real web research (Codex, `round2_deepdive/codex_batch1.md`) found almost no
   prior-SIH duplication signal and comparatively low existing-solution saturation** — unlike
   the other two finalists, which both carry real, cited saturation risk:
   - SIH26117 (the unanimous round-1 #1) sits on top of a heavily commoditized open-source
     space — Open WebUI (~149k GitHub stars), AnythingLLM (~65k), Dify (~153k) all do
     "private ChatGPT plus RAG plus agents." A judge who's seen any of those could read the
     pitch as a repackaged existing tool unless it leads hard with a genuinely new layer
     (a sovereignty-evidence/zero-egress-proof angle exists and is real, but it's an uphill
     framing fight in a fast deck-only screening).
   - SIH26034 (Legal Metrology label scanner) has a **confirmed near-identical SIH 2025
     problem statement** (PIB source cited in `codex_batch1.md`) with a public solution
     already on YouTube (`INSPECTO | AI-Powered Compliance Checker | SIH 2025`). This is the
     closest thing to a smoking gun for "a judge has already seen this."
3. **The pitch itself is easy for a general screening panel to grasp emotionally** — "AI reads
   workplace safety reports and flags which near-misses were about to become fatal accidents"
   lands in one sentence, unlike SIH26117's enterprise-IT "sovereign agentic workbench" framing
   or SIH26121's petroleum-engineering jargon (WOB, ROP, dogleg severity), which is real domain
   depth but risks losing a non-specialist internal-college judging panel in the first slide.

### Real risk, stated honestly

OIL's actual incident report data is sensitive and not public (per `codex_batch1.md`, and a
cited 2024 Nature Scientific Reports paper on the same underlying problem — PSIF classification
— notes real-world label scarcity: only 2,734 positives in 2.2M records). For the **screening
round specifically**, this doesn't matter — it's deck-only, no live demo, and a synthetic
incident-report corpus plus a published safety taxonomy (IOGP Life-Saving Rules, cited in the
research) is a fully credible stand-in, the same "mix of real-public-plus-synthetic" pattern the
MetroMind pitch already used. It becomes a real constraint only after qualifying round 1, same
as MetroMind's own corpus-sourcing situation was — not a reason to avoid the pick now.

### The distinctive angle to actually pitch (from `codex_batch1.md` §3c)

Don't pitch "a text classifier for safety reports" — every team that touches this space will
default to that. Pitch a **barrier-failure knowledge graph**: extract the causal chain per
report (hazard → exposure → failed barrier → potential fatal mechanism → which IOGP
Life-Saving Rule it violates), not just a binary flag. Use positive-unlabeled learning framed
explicitly around label scarcity (most unsafe-act reports are unverified, not confirmed
negatives) and optimize for recall (F2/PR-AUC) with the stated reasoning that missing a real SIF
precursor is worse than over-flagging. This is a technically substantive story a judge can
follow in three slides, and it's the kind of thing Shubh's actual NLP/document-intelligence
background (from the MetroMind work) transfers directly onto.

## Runner-up: SIH26117 (MRPL — Sovereign On-Premise Agentic AI Workbench)

Keep this as the backup if Shubh specifically wants to showcase the local-LLM-serving stack he
already has in production (`vault-rag-agent`, llama.cpp, FastEmbed). It's the single best
team-fit match and the unanimous round-1 favorite — the only real risk is commoditization
optics, which is manageable **if and only if** the deck leads with the zero-egress-proof /
policy-gated-tools differentiator from the first slide, never with "we built a private chatbot."

## Third option: SIH26121 (Oil India — eRTMAC-NWIS Nearby Wells Intelligence)

The lowest-competition pick by a wide margin (Antigravity's research in
`round2_deepdive/antigravity_batch2.md` calls it near-zero — 98% of student teams are expected
to avoid petroleum-engineering domain jargon entirely) with an excellent open dataset (Equinor
Volve Field). Worth it only if Shubh is confident the deck can make offset-well drilling
decision support land emotionally with a general judging panel in the time available — real risk
is judges not grasping the domain quickly enough to appreciate the technical depth.

## What to actually submit tonight

**PS Title:** AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in OIL's
Unsafe-Act/Unsafe-Condition and Near-Miss Reports
**Category:** Software
**PS Number:** SIH26165
