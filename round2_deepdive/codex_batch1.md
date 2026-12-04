# Round 2 Deep-Dive: SIH 2026 Problem Statement Selection

Search date: 2026-08-22  
Scope: live web search plus official SIH 2026 page, official SIH 2024 XLSX, official older `problemStatements.xlsx` that matches the SIH 2023 count, targeted indexed searches for SIH 2025, GitHub, papers, and commercial products.  
Important limitation: the live official `https://sih.gov.in/sih2025PS` page downloaded during this pass had an empty `<tbody>` in plain HTML. I could verify one SIH 2025 Legal Metrology prior via PIB, but I could not perform a complete official 2025 row-by-row scrape from that page.

## Executive Read

| PS | Prior SIH repeat signal | Existing-solution saturation | Solo pitch feasibility | Selection read |
|---|---:|---:|---:|---|
| SIH26117 - Sovereign on-prem agentic AI workbench | Medium: 2023 offline LLM and 2024 enterprise assistant echoes, but not exact | Very high | High for pitch, medium for demo | Strong if pitched around verifiable sovereignty, not "another Open WebUI" |
| SIH26100 - GeM bid compliance verification | Medium: 2023 GeM/procurement-compliance echoes, not exact | High | Medium: portal/API credibility is the weak point | Viable, but must avoid claiming real government integrations |
| SIH26165 - SIF precursor NLP for OIL reports | Low prior-SIH signal found | High research/product specificity | Medium-high for pitch, data is sensitive | Technically rich and judge-friendly if framed as safety-risk intelligence, not generic classification |
| SIH26034 - Legal Metrology packaged commodity compliance | High: very close SIH 2025 problem | High | High for pitch | Risky due to obvious prior-SIH duplication; only choose with a sharp offline/mobile inspection angle |
| SIH26099 - Material code harmonization across CPSEs | Low exact prior-SIH signal found | High commercial MDM saturation | Medium: sample data can be mocked, ERP integration cannot | Good enterprise problem, but needs a graph/governance angle to stand out |

## Sources Used Repeatedly

- Official SIH 2026 page: `https://sih.gov.in/sih2026PS`
- Official SIH 2024 spreadsheet: `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`
- Official older/SIH 2023-sized spreadsheet found via SIH search result: `https://www.sih.gov.in/letters/problemStatements.xlsx`
- SIH 2025 official page limitation: `https://sih.gov.in/sih2025PS` downloaded as HTML but actual rows were empty in the table.
- SIH 2025 official/PIB Consumer Affairs statement: `https://www.pib.gov.in/PressReleasePage.aspx?PRID=2178592`

---

## 1. SIH26117 - Sovereign On-Premise Agentic AI Workbench using Open-Weight Multimodal LLMs for Confidential Industrial Work

Official 2026 anchor: SIH 2026 describes an air-gapped, self-hosted AI workbench for MRPL that supports multiple open-weight models, local tools, scanned PDFs, drawings/images, local knowledge base grounding, deliverable generation, sandboxed code execution, and visible proof that no external calls occur. Source: `https://sih.gov.in/sih2026PS` around SIH26117.

### a. Past SIH exact/close match

I did not verify an exact 2023/2024/2025 repeat. I did find close prior themes:

- SIH 2023 `SIH1450`: "Develop and deploy a Large Language Model (LLM) based tool for generating human like responses to natural language inputs for network not connected over internet." This is a strong thematic predecessor: offline LLM, no internet, summarization/reformatting, compatible open-source models. Source: `https://www.sih.gov.in/letters/problemStatements.xlsx`.
- SIH 2024 `SIH1706`: "Intelligent Enterprise Assistant: Enhancing Organizational Efficiency through AI-driven Chatbot Integration" for GAIL. It includes employee Q&A and document processing, but it is not sovereign/air-gapped/agentic/multimodal in the MRPL sense. Source: `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`.

Unverified: I could not complete a full official SIH 2025 row scrape due to the empty rendered table issue. Targeted exact web searches for the 2026 title and phrases like "Sovereign On-Premise Agentic AI Workbench" did not reveal a 2025 SIH duplicate.

### b. Existing projects/products/papers solving it

Saturation is very high. Many teams will discover the same building blocks:

- Open WebUI is a major self-hosted/offline AI UI with Ollama/OpenAI-compatible runner support, RAG, and roughly 149k GitHub stars in the live GitHub page I checked. Source: `https://github.com/open-webui/open-webui`.
- AnythingLLM describes itself as a local-first agent experience with local AI, RAG, self-hosted AI, multimodal, and agent orchestration tags; GitHub showed about 65k stars. Source: `https://github.com/Mintplex-Labs/anything-llm`.
- Dify is a high-visibility open-source agentic workflow/RAG platform, deployable self-hosted/VPC/cloud, with model management and tool agents; GitHub showed about 153k stars. Source: `https://github.com/langgenius/dify`.
- Mattermost documents "Sovereign AI" as organizational control over data, processing, and infrastructure, with self-hosted LLM options, MCP/data-source integration, and self-hosted vector DB options. Source: `https://docs.mattermost.com/agents/docs/sovereign_ai.html`.
- Sovereign Agentic OS is a pre-beta, portable, open-source sovereign/agentic stack that claims Kubernetes, on-premises, and fully air-gapped operation with governed tool calls and no external API requirement. Source: `https://www.sovereign-agentic.com/`.

Conclusion: the base "private ChatGPT with RAG" idea is saturated. The differentiator must be verification, governance, industrial workflows, and multimodal deliverables.

### c. Distinctive non-obvious technical angle

Pitch a "sovereignty evidence layer" rather than just an offline chat UI:

- Network egress proof: a local eBPF/Wireshark-style monitor that produces a signed "zero external call" attestation per task.
- Policy-gated agent tools: every file read/write, shell execution, OCR call, retrieval query, and model call goes through an OPA/Rego policy decision with an audit event.
- Task-class model router: classify tasks as code, scanned document, drawing/image, spreadsheet/calculation, or drafting, then route to specialized open models with cost/latency/accuracy trace.
- Industrial deliverable pack: generate a Word approval note, a spreadsheet calculation with formulas, a code patch, and a source-cited report from a sample inspection PDF/P&ID.
- "Red-team leakage test": intentionally include honeytoken strings in local docs and show they never leave the host and are redacted from generated shareable outputs.

Most teams will demo Open WebUI plus Ollama. This angle makes the judging story about auditability and regulated industrial adoption.

### d. Feasibility red flags for a solo pitch in one week

- Real 120B-class model hardware is not realistic. The PS allows smaller open-weight models for demonstration, so the pitch can be credible if it names a quantized model path and mock hardware sizing.
- Agentic reliability is hard. For a pitch-only submission, show one deterministic scripted task trace and a roadmap for broader autonomy.
- Multimodal P&ID/drawing understanding is risky without real industrial drawings. Use public sample P&IDs/scanned PDFs as the official PS permits, but do not overclaim accuracy.
- Security proof is easier to pitch than actual production hardening. Include clear boundaries: single-node prototype, no real MRPL data, no production certification.

---

## 2. SIH26100 - AI-Powered Integrated Bid Compliance Verification Platform for GeM Procurement

Official 2026 anchor: SIH 2026 asks for a platform that verifies bidder compliance for GeM procurement, including Udyam/MSME, GST, PAN/Income Tax, MCA21, Startup India, NSIC, EPFO/ESIC, DigiLocker, Make in India/local content, BIS/DPIIT, blacklisting/debarment, tender-specific checks, compliance score, risk level, recommendation, and audit trail. Source: `https://sih.gov.in/sih2026PS` around SIH26100.

### a. Past SIH exact/close match

I did not verify an exact prior SIH repeat. Close signals:

- SIH 2023 `SIH1360`: "Price comparison of GeM products with other e-marketplaces" - GeM-focused procurement analytics, but price comparison rather than bidder compliance. Source: `https://www.sih.gov.in/letters/problemStatements.xlsx`.
- SIH 2023 `SIH1508`: "Creation of dedicated real time Procurement Data Portal ... including Procurement from MSE Sector and procurement in GeM Portal" - procurement data transparency with GeM mention, not compliance verification. Source: `https://www.sih.gov.in/letters/problemStatements.xlsx`.
- SIH 2023 `SIH1378`: a tool/application for procurement and contract regulatory/policy/guideline compliance and reporting. This is conceptually close to compliance knowledge management, but not bidder document verification. Source: `https://www.sih.gov.in/letters/problemStatements.xlsx`.
- SIH 2024 `SIH1682`: "Centralized Automated Solution for Price Estimation & Reasonability" - government procurement reasonability, not bidder statutory verification. Source: `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`.

Unverified: complete official SIH 2025 row scan was not possible from `sih2025PS` HTML. Targeted searches for the exact 2026 title and "GeM bid compliance verification" did not surface a prior exact SIH match.

### b. Existing projects/products/papers solving it

Saturation is high in generic tender/bid compliance, but low for India-specific multi-portal GeM statutory verification.

- Specgen markets on-premise/air-gapped AI bid evaluation, requirement-by-requirement compliance matrices, bid scoring, traceability, local OCR/indexing/LLMs, and no external AI API. Source: `https://specgen.ai/buyers`.
- TenderAI markets tender/RFP compliance verification, risk scoring, evidence mapped to source documents, pass/fail compliance gates, and auditability. Source: `https://tenderai.ai/`.
- Procurement Sciences' Awarded AI is an end-to-end government contracting AI platform for opportunity finding, proposal strategy/drafting/review, bid/no-bid, and post-submission workflows. Source: `https://www.procurementsciences.com/platform`.
- GitHub/open-source signal exists but is much weaker than commercial: examples include `Harsh-Git39/TenderGuardian`, described as an AI tender compliance tool, and GitHub topic results for tender evaluation. Sources: `https://github.com/Harsh-Git39/TenderGuardian`, `https://github.com/topics/tender-evaluation`.
- Research adjacency: DOCUEVAL proposes customizable LLM document evaluation workflows with traceability/logging, but it is not procurement-specific. Source: `https://arxiv.org/abs/2511.05496`.

### c. Distinctive non-obvious technical angle

Pitch "evidence-grade compliance adjudication" with a government-portal simulator:

- Convert every tender clause into a typed requirement object: source page, legal basis, bidder field, acceptable evidence, verification source, failure mode, and escalation rule.
- Use a portal-adapter abstraction: real integrations are replaced in the pitch by sandbox connectors for GST/Udyam/PAN/MCA/DigiLocker-style mock APIs, each returning signed JSON evidence.
- Build a "discrepancy graph": link bidder legal name, PAN, GSTIN, Udyam, directors, OEM letter, bank, and uploaded docs into an entity-resolution graph; flag conflicts like name mismatch, expired registration, missing local-content evidence, or OEM authorization not tied to the bidder.
- Add explainable risk, not just score: a procurement officer should see "mandatory disqualifier", "curable deficiency", "needs manual review", and "not applicable" categories.

Most student teams will stop at OCR plus checklist. This angle makes it look like a procurement-grade decision-support system.

### d. Feasibility red flags for a solo pitch in one week

- Real government portal integration is the main credibility risk. GeM itself blocked my direct FAQ page fetch with an information-security block in the browser tool, which is a useful warning that automated portal access may be restricted. Source attempted: `https://gem.gov.in/userFaqs/seller`.
- Public APIs for PAN/ITR/GST/DigiLocker/MCA/EPFO/ESIC may require credentials, consent, payment, CAPTCHA, or government onboarding. Do not claim live integration unless verified.
- Dummy bidder/tender datasets are explicitly allowed by SIH 2026, so a pitch can credibly use mock portal adapters and synthetic documents.
- Legal correctness is risky. The deck should position AI as "decision support with audit trail"; the official PS also says final qualification remains with the procurement officer.

---

## 3. SIH26165 - AI/NLP Engine to Detect Serious Injury and Fatality Precursors in OIL Unsafe-Act/Unsafe-Condition and Near-Miss Reports

Official 2026 anchor: SIH 2026 asks for an engine that ingests OIL free-text UA/UC, near-miss and incident reports; classifies SIF-potential vs non-SIF-potential; maps to IOGP Life-Saving Rules such as Energy Isolation, Hot Work, Confined Space, Line of Fire; and dashboards precursor density by site/activity/location/barrier failure. Source: `https://sih.gov.in/sih2026PS` around SIH26165.

### a. Past SIH exact/close match

I did not verify an exact prior SIH 2023/2024/2025 repeat. Spreadsheet scans found only weak safety/AI adjacent statements, not SIF precursor NLP:

- SIH 2023 had oil/gas/refinery safety adjacency such as `SIH1308` "Threat zone of an explosion particularly in oil and gas handling industries or refineries", but not unsafe-act report NLP or SIF precursor classification. Source: `https://www.sih.gov.in/letters/problemStatements.xlsx`.
- SIH 2024 search hits were generic safety/anomaly/AI items, not SIF precursor classification. Source: `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`.

Unverified: complete official SIH 2025 row scrape was blocked by the empty table issue. Targeted searches for "Serious Injury Fatality SIH 2025", "SIF precursors Smart India Hackathon", and the exact 2026 title did not reveal a prior exact SIH listing.

### b. Existing projects/products/papers solving it

Saturation is high in the exact technical literature and commercial EHS software, even if open-source code is not abundant.

- A 2024 Scientific Reports paper, "Automatic identification of incidents involving potential serious injuries and fatalities (PSIF)", proposes binary PSIF classification from incident records using a pre-trained transformer plus XGBoost, weak labeling, and F2 optimization. It explicitly says manual PSIF flagging requires expert review and is costly. Source: `https://www.nature.com/articles/s41598-024-58824-y`.
- VelocityEHS launched "AI PSIF Insights" in 2025, which analyzes incident and near-miss reports, flags PSIF incidents, provides reasoning, keeps human-in-the-loop validation, and claims 30-50 percent reduction in manual triage time. Source: `https://www.ehs.com/press_releases/velocityehs-launches-new-psif-ai-to-identify-the-next-serious-injury-or-fatality-before-it-happens/`.
- IOGP Life-Saving Rules are mature industry doctrine; IOGP says 376 deaths in 2008-2017 might have been prevented by following the rules, and it provides Line of Fire materials and rule assets. Source: `https://www.iogp.org/workstreams/safety/safety/life-savingrules/`.
- An arXiv/Automation in Construction paper "Automatically Learning Construction Injury Precursors from Text" compares CNN, HAN, and TF-IDF/SVM for learning injury precursors from accident reports and explains predictive text patterns. Source: `https://arxiv.org/abs/1907.11769`.

### c. Distinctive non-obvious technical angle

Pitch a "barrier failure and life-saving rule knowledge graph" rather than a generic SIF classifier:

- Extract structured incident facets: energy source, activity, exposure pathway, missing/failed barrier, control type, location, contractor/vendor, shift, job role, equipment, and consequence potential.
- Map each report to both a binary PSIF decision and a causal chain: "hazard -> exposure -> failed barrier -> potential fatal mechanism -> IOGP rule".
- Use positive-unlabeled learning: most unlabeled unsafe-act reports are not verified negatives. Acknowledge label scarcity and train with weak labels and safety-expert rules, then rank for human review.
- Optimize for recall using F2/PR-AUC and calibrate confidence, because missing true SIF precursors is worse than sending extra reports to HSE review.
- Add "precursor density normalization": dashboard should not just count PSIFs; normalize by reporting volume and exposure hours to avoid punishing sites with better reporting culture.

Most teams will use BERT and a dashboard. This angle shows awareness of safety science, label bias, and operational decision-making.

### d. Feasibility red flags for a solo pitch in one week

- OIL's real UA/UC/near-miss reports are sensitive and not public. The official 2026 statement lists OIL data availability but does not provide a public dataset.
- A credible mock dataset is possible using synthetic incident narratives plus public safety taxonomies, but the deck must clearly say synthetic training/evaluation is a stand-in.
- SIF labels are rare. The Scientific Reports paper reports only 2,734 PSIF-labeled positives in 2.2 million records, illustrating class imbalance and label scarcity. Source: `https://www.nature.com/articles/s41598-024-58824-y`.
- Domain expertise matters. The pitch should include a human-in-the-loop review queue and not claim fully automated qualification.

---

## 4. SIH26034 - Software System to check compliance of Packaged Commodities under Legal Metrology Rules 2011 by scanning products, images and labels

Official 2026 anchor: SIH 2026 asks for scanning packaged commodity labels/product images/listings, extracting mandatory Legal Metrology declarations, checking completeness/correctness/placement/readability/font size, generating reports, storing inspection history, and providing enforcement dashboards. Source: `https://sih.gov.in/sih2026PS` around SIH26034.

### a. Past SIH exact/close match

This has the strongest prior-SIH duplication signal of the five.

- SIH 2025 had "Automated Compliance Checker for Legal Metrology Declarations on E-Commerce Platforms." PIB describes the tool as scanning e-commerce listings, extracting text from product images using OCR, validating via a rule engine based on Legal Metrology guidelines, flagging missing MRP/country of origin, and providing a regulator dashboard. Source: `https://www.pib.gov.in/PressReleasePage.aspx?PRID=2178592`.
- The 2026 version is broader because it includes retail product/package scanning and label images, not only e-commerce listings, and it explicitly includes font size/readability and inspection history. But the core OCR + LMPC rule engine + dashboard was already a 2025 SIH problem.

This is not just thematic similarity; it is close enough that many students can reuse SIH 2025 decks/repos/videos. Example public SIH 2025 solution signal: YouTube result "INSPECTO | AI-Powered Compliance Checker | SIH 2025" for SIH25057, described as validating mandatory declarations. Source: `https://www.youtube.com/watch?v=gxGdQsKqd04`.

### b. Existing projects/products/papers solving it

Saturation is high.

- Legal basis is well documented. A PIB 2024 release lists mandatory declarations under the Legal Metrology (Packaged Commodities) Rules, 2011, including manufacturer/packer/importer, country of origin, common/generic name, net quantity, month/year, MRP, unit sale price, best before/use by, and consumer care details. Source: `https://www.pib.gov.in/PressReleasePage.aspx?PRID=2033114`.
- A 2025 arXiv paper benchmarks open-source OCR systems Tesseract, EasyOCR, PaddleOCR, and TrOCR on packaging labels and notes challenges such as multilingual text, dense layouts, varied fonts, glare, and curved surfaces. Source: `https://arxiv.org/abs/2510.03570`.
- Roboflow published a 2026 tutorial for automated food-label compliance with computer vision, detection, OCR, and validation logic. Source: `https://blog.roboflow.com/automate-fda-label-compliance/`.
- Commercial packaging workflow tools already market Legal Metrology compliance automation, including AI-powered text/font detection for LMPC requirements. Example: Artwork Flow. Source: `https://www.artworkflowhq.com/resources/legal-metrology-compliance-for-packaging-teams`.
- GitHub has relevant prototypes, e.g. `nicolasgioanni/Compliance-Label-Assistant`, which extracts label fields and applies deterministic verification rules, though for alcohol labels and not India LMPC. Source: `https://github.com/nicolasgioanni/Compliance-Label-Assistant`.

### c. Distinctive non-obvious technical angle

If selecting this despite prior-SIH risk, pitch "field inspection geometry and evidence capture":

- Use camera calibration/reference object detection to estimate actual printed font height in millimeters, not just OCR text presence.
- Separate packaging planes using segmentation and perspective correction so MRP/net quantity/manufacturer fields can be read on curved/glossy packets.
- Generate court-ready evidence bundles: original image, rectified crop, OCR text, field bounding boxes, rule citation, violation category, confidence, and inspector signature.
- Add offline-first mobile inspection mode with later sync, because enforcement officers may inspect retail locations with poor connectivity.
- Add "same SKU compliance drift": compare repeated scans of the same product batch/SKU over time to detect sticker overlays, altered MRPs, or inconsistent declarations.

Most teams will do OCR plus checklist. Geometry, evidence, and offline enforcement workflow are the differentiators.

### d. Feasibility red flags for a solo pitch in one week

- Prior-SIH duplication is the biggest strategic risk. A judge may have seen the 2025 e-commerce version.
- Font-size measurement from arbitrary consumer images is technically hard without scale reference, camera metadata, and perspective correction.
- Legal rules have exceptions by package size, product category, retail/institutional use, amendments, and e-commerce context. A simple rule engine may be easy to attack.
- For pitch-only, feasibility is high if scoped to 8-10 mandatory declarations and a mocked inspection workflow. Avoid claiming legal finality.

---

## 5. SIH26099 - AI-Driven Standardization and Harmonization of Material Codes Across CPSEs

Official 2026 anchor: SIH 2026 asks for an AI-powered National Unified Material Master Framework for CPSEs to detect identical/duplicate/near-duplicate/functionally equivalent materials across ERP/SAP systems, recommend standardized descriptions/specifications/classifications/common national material code, retain mappings to legacy CPSE material codes, support approval workflows, audit trail, analytics, and SAP/ERP integration. Source: `https://sih.gov.in/sih2026PS` around SIH26099.

### a. Past SIH exact/close match

I did not verify an exact prior SIH repeat in 2023/2024, and targeted searches did not reveal a 2025 exact match.

Weak adjacent prior:

- SIH 2024 `SIH1782` involved similarity checking and compliance rules for proposed publication titles against an existing title database. This is only algorithmically adjacent: duplicate/similarity detection plus guideline checks, not material master harmonization. Source: `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`.
- I did not find 2023/2024 official spreadsheet rows with "material code", "material master", "CPSE", "SAP", or "ERP harmonization" matching this topic. Source scans: `https://www.sih.gov.in/letters/problemStatements.xlsx`, `https://www.sih.gov.in/letters/SIH_PS_2024.xlsx`.

Unverified: complete official SIH 2025 row scrape was not possible from the official page HTML.

### b. Existing projects/products/papers solving it

Commercial saturation is high; open-source exact saturation is moderate/low.

- SPARETECH discusses master data cleansing/harmonization, duplicate and end-of-life checks, original manufacturer enrichment, and a global spare-parts database with 20M+ products and 5,000+ suppliers. Source: `https://sparetech.io/en/blog/master-data-cleansing-and-harmonization`.
- Verdantis markets MDM Suite features for harmonization, integrity/governance, spare-parts enrichment, obsolescence detection, data normalization, document extraction, multilingual data management, and material master data domains. Source: `https://www.verdantis.com/master-data-harmonization/`.
- SAP itself has master data duplicate-check capabilities in S/4HANA/MDG ecosystems, though the SAP help page opened with minimal content in the browser tool. Search result source: `https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/bc6b9325fedd4344a84412b2195064fa/fea6944b2b2b4d67ab953627d90b52da.html`.
- AtroCore is an open-source MDM and system-integration platform, but it is a general MDM foundation rather than an AI material-code harmonizer. Source: `https://github.com/atrocore/atrocore`.
- Other commercial data-quality vendors discuss SAP material master duplicate detection and AI/on-prem master data enrichment, including AI2COE, Cygnet, Apicon, and Codasol. Examples: `https://www.ai2coe.com/solutions/sap-material-master-duplicate-detection`, `https://www.cygnet.one/products/cygnet-material-master-intelligence/`, `https://www.apicon.de/en/sap-solutions/sap-stammdaten-cockpit-apicon-data-master/machine-learning-for-sap-master-data-management/`.

### c. Distinctive non-obvious technical angle

Pitch a "material identity graph with explainable equivalence," not just fuzzy matching:

- Build a canonical attribute schema by material family: valves, bearings, pipes, cables, chemicals, safety equipment, fasteners, pumps, etc.
- Parse noisy descriptions into normalized attributes: noun/modifier, dimensions, grade, material, pressure rating, standard, make/model, MPN, UOM, plant context.
- Use graph-based equivalence: nodes are legacy material codes, supplier part numbers, standards, OEMs, specs, purchase orders, and plants; edges are "same as", "substitute for", "near duplicate", "not equivalent because".
- Explain every recommendation: "same MPN and dimensions, same BIS/ASTM standard, UOM convertible, different spelling only" versus "similar text but different pressure rating - manual review."
- Generate the "Common National Material Code" as a governed identifier with versioning, not an AI hallucinated code: family prefix + normalized attributes + check digit + approval state.

Most teams will use embeddings and cosine similarity. A graph plus typed attribute extraction plus rejection explanations is much more defensible for CPSE procurement.

### d. Feasibility red flags for a solo pitch in one week

- Real CPSE material master data is not public; the official PS says CPSE/sample data is to be provided. For pitch-only, create synthetic SAP-style rows and cite this assumption.
- Domain normalization is deep. "MS bolt 10mm" style examples are easy; real MRO descriptions can include ambiguous abbreviations, legacy standards, UOM differences, and plant-specific substitutions.
- ERP integration is impossible to prove in a week without a sandbox. Pitch CSV/SAP IDoc/OData adapter mockups instead of live SAP.
- Commercial vendors already solve much of this for industry. The deck must emphasize CPSE-wide governance, transparent equivalence decisions, and "One Nation - One Material Code" traceability.

---

## Final Ranking for Same-Day Decision

1. Best standout potential: SIH26165 SIF precursor NLP. It has strong research/product prior art but low SIH-repeat signal, a serious domain, and a strong judge story if framed around barrier failure, positive-unlabeled learning, and Life-Saving Rules.
2. Best buildable enterprise pitch: SIH26117 sovereign AI workbench. Saturated, but judges may like MRPL's very current framing. Must pitch zero-egress proof and policy governance.
3. Best procurement/governance pitch: SIH26099 material-code harmonization. Not obviously prior-SIH duplicated, commercially saturated, but a graph/governance angle can stand out.
4. Risky but feasible: SIH26100 GeM bid compliance. Strong workflow and impact, but real portal access is a red flag; pitch mock adapters honestly.
5. Highest duplication risk: SIH26034 Legal Metrology. Very close SIH 2025 problem exists. Only choose if the team has a very differentiated enforcement/mobile/geometry evidence story.

