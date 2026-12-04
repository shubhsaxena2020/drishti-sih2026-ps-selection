# Round 1 synthesis — merged shortlist

## Delegate status

- **Codex**: completed, 15-item ranked shortlist. `round1_shortlists/codex.md`
- **Antigravity**: completed, 14-item ranked shortlist. `round1_shortlists/antigravity.md`
- **OpenCode**: failed immediately — 17.wtf relay account exhaustion ("insufficient tokens"),
  same known failure mode as the earlier PPT-deck task. Reassigned to Qwen Code.
- **Qwen Code**: reassigned OpenCode's slot, also failed (`EngineCore` API error on first call).
  Given the 8pm same-day deadline, a third replacement wasn't chased — proceeding on 2
  independent lenses, which already show strong convergence (below).
- **Hermes**: completed after ~10 minutes of buffered silence (its known behavior), landed a
  full independent 15-item shortlist. `round1_shortlists/hermes.md`

## Convergence — the strongest signal in this round

**All three independent AIs, working blind to each other from the same raw 220-row CSV,
picked the same #1: SIH26117 (MRPL's Sovereign On-Premise Agentic AI Workbench).** Unanimous
rank-1 agreement across 3 separate models is about as strong a "not the obvious generic pick,
but genuinely the best fit" signal as this framework can produce.

Full 3-way overlap:

| PS Number | Title (short) | Codex | Antigravity | Hermes | Avg (present lenses) |
|---|---|---:|---:|---:|---:|
| **SIH26117** | Sovereign On-Prem Agentic AI Workbench (MRPL) | 1 | 1 | 1 | **1.0 — unanimous** |
| SIH26165 | AI/NLP SIF Precursor Detection (Oil India) | 2 | 5 | 7 | 4.7 |
| SIH26045 | IP-SAKTI Sahayak — Ayurveda IP/regulatory RAG | 15 | 13 | 2 | 10.0 (split: Hermes rates it #2, Codex/Antigravity rate it their riskiest pick — a real disagreement to resolve in Round 2/3, not just noise) |
| SIH26100 | AI Bid Compliance Verification, GeM Procurement | 4 | 2 | — | 3.0 (2-way) |
| SIH26034 | Legal Metrology Label Scanner | 6 | 3 | — | 4.5 (2-way) |
| SIH26099 | Material Code Standardization, CPSEs | 3 | 7 | — | 5.0 (2-way) |
| SIH26167 | SatQuery AI — ISRO remote-sensing VLM | — | 6 | 4 | 5.0 (2-way) |
| SIH26018 | Land Record Digitization (OCR/doc-intel) | 8 | — | 8 | 8.0 (2-way) |
| SIH26155 | Network Security Compliance Auditor | 7 | 10 | *excluded as trope* | disputed — Hermes explicitly flagged this as an overcrowded cyber trope |
| SIH26121 | eRTMAC-NWIS Offset Well Knowledge (Oil India) | 9 | 12 | — | 10.5 (2-way) |
| SIH26182 | Crypto Wallet Attribution via Graph ML | — | 4 | *excluded, flagged for re-check* | disputed — Hermes down-ranked it as a "cyber trope" by default but explicitly said this needs confirming against what other AIs did; Antigravity did NOT skip it (ranked #4), so this is a real disagreement, not confirmation |
| SIH26066 | OceanEmbed — subsurface ocean temp from satellite | 12 | — | 3 | 7.5 (2-way) |
| SIH26188 | Fake Identity/Document Forensics (MHA) | — | 8 | 9 | 8.5 (2-way) |
| SIH26104 | Voice-Cloning Real-Time Detection (AICTE) | — | 11 | 6 | 8.5 (2-way) |
| SIH26142 | Super-Resolution Mapping, satellite imagery | 10 | — | 14 | 12.0 (2-way) |

Hermes independently surfaced several new candidates worth keeping as backups even though they
weren't in Round 2's deep-dive batch (time-boxed to 10, given the deadline): SIH26176 (ORCA
multi-agent marine reasoning, ISRO), SIH26171 (on-device browser-agent visual perception,
ISRO), SIH26054 (DRDO UAV engine digital-twin fault prediction), SIH26162 (industrial fire
detection via satellite+OSM fusion), SIH26009 (manganese reserve identification via ML+space
tech).

| PS Number | Title (short) | Codex rank | Antigravity rank | Avg rank |
|---|---|---:|---:|---:|
| **SIH26117** | Sovereign On-Premise Agentic AI Workbench (MRPL) | 1 | 1 | **1.0** |
| SIH26100 | AI Bid Compliance Verification for GeM Procurement | 4 | 2 | 3.0 |
| SIH26165 | AI/NLP SIF Precursor Detection (Oil India) | 2 | 5 | 3.5 |
| SIH26034 | Legal Metrology Packaged-Commodity Label Scanner | 6 | 3 | 4.5 |
| SIH26099 | AI Material Code Standardization Across CPSEs | 3 | 7 | 5.0 |
| SIH26155 | AI Multi-Vendor Network Security Compliance Auditor | 7 | 10 | 8.5 |
| SIH26121 | eRTMAC-NWIS Offset Well Knowledge Platform (Oil India) | 9 | 12 | 10.5 |
| SIH26045 | IP-SAKTI Sahayak — Ayurveda IP/regulatory RAG assistant | 15 | 13 | 14.0 |

Both delegates independently flagged SIH26045 as the riskiest of their own picks (it reads
close to "chatbot-for-X," an explicitly down-ranked trope) — kept in the Round 2 set but marked
lower-confidence.

## Strong single-source picks worth a closer look

Not confirmed by both lenses, but flagged as distinctly non-obvious by whichever delegate found
them — carried into Round 2 rather than dropped, since a single-lens miss doesn't mean a bad
pick, just less redundant evidence yet:

- **SIH26167** (ISRO) — SatQuery AI, vision-language remote-sensing assistant. High prestige,
  Antigravity-only.
- **SIH26182** (MHA) — Crypto wallet attribution via graph ML / blockchain intelligence.
  Antigravity-only.
- **SIH26006** (Ministry of Steel) — Freight/vessel-chartering forecasting model. Both delegates
  independently called maritime logistics an "uncontested" hackathon domain even though only
  Antigravity kept it in its top 15.

## What's carried into Round 2 (10 candidates)

SIH26117, SIH26100, SIH26165, SIH26034, SIH26099, SIH26155, SIH26121, SIH26045, SIH26167,
SIH26182 — real web research on prior-SIH usage, existing open-source saturation, and a
genuinely distinctive technical wedge for each.
