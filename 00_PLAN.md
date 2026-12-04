# Plan — Selecting a new SIH 2026 problem statement for Team DRISHTI

## Why this exists

College group message received 22 Aug 2026 (~5:15pm): SIH problem statements were refreshed
for 2026. Every team must re-submit an updated Problem Statement Title/Category/PS Number via
a Google Form. **Deadline: 22 August 2026, 8:00 PM** — same day, ~2.5 hours from when this
research started (5:31pm). This is a hard constraint on how this research is paced: the goal
is a confident, well-evidenced pick ready for Shubh to review and submit well before 8pm, not
a 2-hour research marathon that blows the deadline.

Full source: https://sih.gov.in/sih2026PS — 220 confirmed problem statements (170 Software,
50 Hardware) across 30 organizations and 18 themes, scraped in full via Playwright (the site
blocks Firecrawl/Jina's scrapers with antibot detection; direct browser automation was the
only working method). Raw list: `01_full_ps_list.csv`.

## Explicit user requirement — avoid the "everyone gets the same suggestion" trap

The old PS (KMRL document intelligence / MetroMind) was independently suggested by ChatGPT and
other generic AIs to Shubh, and — per his report — to many other teams too, meaning it likely
faces heavy internal-hackathon competition. The single most important filter for this round:
**does not read like the "obvious" pick a generic AI assistant would hand any team by default**
(crowd-management AI, generic chatbot-for-X, generic disaster-prediction AI, generic traffic AI
— themes so broad and so frequently used as SIH/hackathon examples that they're guaranteed to
be oversubscribed). Genuine AI/ML relevance is still required; "unique" must not come at the
cost of "doesn't actually need AI."

## Team constraint (real, from the MetroMind blueprint, still true for this team)

Shubh is the sole builder — full-stack (React/Vite/Tailwind, Python/FastAPI, Postgres/pgvector)
plus AI/ML (RAG pipelines, local LLM serving via llama.cpp, embeddings, document intelligence,
OCR/NLP). The other four team members (Shlok, Sugandhi, Vaishnavi, Sunami) have zero
build-relevant skills — their role is presentation only. This means:
- **Software category is strongly preferred over Hardware** — no fabrication, no embedded/IoT
  sourcing, no physical prototyping capacity exists on this team.
- Screening round (31 Aug–2 Sep) is pitch-deck-only, no live demo — so PS choice should
  optimize for "explainable and demoable via slides/mockups," not "buildable in a week."
  Actual build only starts after qualifying round 1.
- Prior domain strength is document AI / RAG / NLP, but the user is open to a different domain
  if the fit and uniqueness case is genuinely strong — this is not a hard constraint.

## Pipeline (multi-AI framework, coordinator stays minimal)

1. **Round 1 — parallel independent triage** (Codex, Hermes, OpenCode, Antigravity, all
   working blind to each other from the same raw CSV): each filters the full 220-item list
   down to statements with real AI/ML relevance, flags the "generic AI would suggest this to
   everyone" traps, scores for uniqueness + team fit + software-only feasibility, returns a
   ranked top-10-15 shortlist with rationale per pick. Four independent lenses catch more of
   the whitespace than one pass would.
2. **Coordinator synthesis** — merge the four shortlists, dedupe, keep every PS that scored
   well on more than one independent lens as higher-confidence, flag single-source picks as
   worth a closer look rather than dismissing them.
3. **Round 2 — deep-dive research on the merged shortlist** (split across delegates): for each
   surviving candidate — has this exact PS or a near-identical one appeared in a past SIH
   (2023/2024/2025)? Are there existing GitHub repos/open solutions already covering this
   ground (competition-saturation signal)? What's a genuinely distinctive technical angle for
   it that most teams wouldn't think of? Real web search required, not guessing.
4. **Round 3 — adversarial review** (different delegate than whoever produced each candidate's
   research): actively try to kill the top 3-5 picks — too hard for a solo builder in the
   timeline, too data-dependent (no realistic dataset access), too niche (judges won't
   understand it), secretly common despite looking unique, etc.
5. **Coordinator final synthesis** — one ranked recommendation doc with the winner, 2-3
   runners-up, and the reasoning trail, written directly for Shubh to read cold when he's back
   from coaching.

## Stopping condition

Two rounds of delegate work per candidate (research, then adversarial check) — no open-ended
re-looping. Target: final recommendation doc complete well inside the 2.5-hour window before
the 8pm form deadline.
