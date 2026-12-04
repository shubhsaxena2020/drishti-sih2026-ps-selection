# Hermes — Round 1 PS Shortlist (SIH 2026)

Date: 22 Aug 2026 · Solo-builder team · Software-only · RAG + document-intelligence + local-LLM background · Deck-only screening round
Source: `01_full_ps_list.csv` (220 rows, 170 Software / 50 Hardware)

## Filter pipeline applied
1. **Category = Software only** → 170 candidates (50 Hardware rows discarded in full).
2. **Genuine AI/ML load-bearing** → dropped rows that are dashboards, portals, generic platforms, blockchain/identity layers, or pure-MIS with "AI" only in the title (e.g. SIH26043 crowdsourcing platform, SIH26075 Capacity Connect LMS, SIH26089 Cooperative Gig, SIH26044 Ayush Academia portal, SIH26103 Project Monitoring, SIH26060 Antarctic Remote Mgmt, SIH26062/063 Polar logistics/outreach portals, SIH26095 Inspection App, SIH26076 Mausam homepage, SIH26053 Lidar Mapping without ML scope, SIH26019 Policy Innovation portal as generic, SIH26021 Honey Chain blockchain traceability, SIH26115 medical-waste routing app, SIH26041 AR simulator mostly 3D content, SIH26114 Autodesk Forma Site Design — tool-locked, SIH26125 BEL blockchain identity, SIH26117-rival MRPL optimization solver SIH26119, SIH26016 land-acquisition monitoring dashboard, SIH26047 patient case-taking form filler, SIH26013/014/015 geospatial dashboards, SIH26011 3D ULPIN — data heavy, no AI core, SIH26136 startup procurement mechanism, SIH26056 airfare scraping — not ML, SIH26067 3D ocean viz, SIH26137/138/139/140/141 Egreen Quanta — quantum-buzzword with shallow real ML).
3. **Actively down-ranked overused tropes** (these will be picked by any generic AI assistant — flagged here so the cross-check sees I considered and rejected them):
   - **Generic chatbot-for-X:** SIH26042 (vernacular pedagogy chatbot), SIH26068 (WeatherGPT — literal chatbot frame), SIH26090–092 (MSJE advisory bots x3), SIH26097 (voice assistant for skilling), SIH26107 (BIS chatbot), SIH26154 (Gen-AI content transformation).
   - **Generic disaster/weather-prediction AI:** the entire MoES nowcasting cluster SIH26070–086 (18 near-identical "AI/ML for nowcasting/early-warning" rows — single largest trope cluster in this year's list), plus SIH26001 (NER landslide), SIH26092, SIH26084, SIH26085, SIH26083, SIH26092 (flash flood), SIH26191 (hazard red zones), SIH26192 (flash flood hilly).
   - **Generic traffic/transport optimisation:** SIH26027 (rail block planning), SIH26127 (BEL ANPR trajectory), SIH26124 (urban intelligence via bus fleet), SIH26028 (train ETA), SIH26137 (quantum traffic route).
   - **Generic cyber-threat / anomaly / fraud trope (SIH-overcrowded):** SIH26105, SIH26106, SIH26145, SIH26153, SIH26155, SIH26184, SIH26189 — many SIH teams will pick these by default.
   - **Generic "AI for X disease/health" cliché:** SIH26093, SIH26094, SIH26186 (uniformed forces stress monitoring), SIH26028 train ETA.
   - **Generic "AI for agriculture" cliché:** SIH26128, SIH26131, SIH26111 (silage quality), SIH26132 (price discovery) — all very common SIH picks.
4. **Solo-builder distinctive angle for deck-only round:** prefer narrow domain + strong RAG/doc-intel/local-LLM fit, where a sharp architecture diagram + 5-page methodology + mock-query demo can win without a live build. Cross-check the 17 AICTE Student Innovation open-topic rows — kept them out of the active shortlist because they are not specific statements and would risk vague pitches.

## Ranked top-15 shortlist

### Tier 1 — strongest distinctive fit, lowest obvious-pick risk

**1. SIH26117 — MRPL: Sovereign On-Premise Agentic AI Workbench using Open-Weight Multimodal LLMs for Confidential Industrial Work**
- Why-AI-is-real: The solution IS an open-weight multimodal LLM stack wired into an agentic tool-use loop over confidential refinery docs/imagery — LLM/agent engineering is the product, not a buzzword.
- Why-not-obvious-low-competition: Explicit "sovereign / on-prem" mandate and refinery-domain confidentiality kill the default "use ChatGPT" answer; almost no SIH team will pick this because it looks intimidating, but a solo builder who has run a local-LLM stack (vLLM/Ollama + RAG + tool-use) can pitch a clean architecture in a week.
- Feasibility: Deck is straightforward — diagram of vLLM-on-GPU box, retrieval layer over sample SOPs/P&IDs, agentic workflow with safety guardrails. No hardware needed.

**2. SIH26045 — IP-SAKTI Sahayak (Ministry of Ayush): multilingual RAG-based source-cited AI assistant for IP and regulatory guidance in Ayurveda**
- Why-AI-is-real: Genuine cross-lingual RAG over IP treaties, national Ayush regulations, and Ayurveda pharmacopoeia; the "source-cited" requirement forces retrieval-with-citations, not generic LLM chat.
- Why-not-obvious-low-competition: Hyphen-domain (Ayurveda × IP law) is invisible to generic AI assistants; very few teams will find it. Source-citation requirement is also a sharp differentiator vs. chatbot-for-X.
- Feasibility: Excellent for a RAG-focused solo builder — vector store + multilingual embeddings + cited-answer UI is a 1-week deck story; Ayurveda-IP corpus is publicly accessible.

**3. SIH26066 — OceanEmbed (MoES): Satellite Embedding-Based Deep Learning Framework for Reconstruction of Subsurface Ocean Temperature from Surface Observations**
- Why-AI-is-real: Core ML problem — learn an embedding from satellite surface data that reconstructs subsurface temperature; novel architecture, not a dashboard.
- Why-not-obvious-low-competition: Niche earth-observation ML; almost no SIH team has the geospatial/embedding background. Strong ML depth distinguishes from generic weather-prediction picks (which I down-ranked).
- Feasibility: Data is open (satellite SST + Argo floats). Solo builder needs PyTorch + geospatial libs — feasible to mock with public SST/Argo subset for the deck demo.

**4. SIH26167 — SatQuery AI (ISRO): Interactive Vision-Language Assistant for Multimodal Remote Sensing Image Analysis through Text Queries**
- Why-AI-is-real: VLM (vision-language model) grounded on remote-sensing imagery — text-to-segmentation/retrieval over satellite tiles. ML is the product.
- Why-not-obvious-low-competition: ISRO + VLM is hot + niche. Compared to the MoES weather cluster this is a *new* angle. Most SIH teams won't attempt real VLM training; solo builder can pitch a fine-tuning/few-shot adapter over an open VLM (e.g. LLaVA, Qwen-VL) on a small open RS dataset for the deck.
- Feasibility: Realistic — public RS-VQA datasets exist (e.g. RSVQA, VRSBench); deck demo can be a 4–6 image mock-query walkthrough.

**5. SIH26176 — ORCA Marine EcOsystem Reasoning with Collaborative Agents (ISRO)**
- Why-AI-is-real: Multi-agent LLM orchestration that reasons over marine ecosystem data (species, climate vars, ocean chemistry) — agentic design is the technical core.
- Why-not-obvious-low-competition: Multi-agent-for-science framing is rare in SIH; ISRO origin + ecological grounding pushes it past generic "multi-agent chatbot" trope.
- Feasibility: Architecturally pitchable in a week (CrewAI/AutoGen over public OBIS + CMEMS data); deck can show agent graph + sample reasoning trace.

### Tier 2 — strong distinctive angle

**6. SIH26104 — AICTE: AI-Powered Real-Time Detection and Prevention of Voice Cloning Impersonation Attacks**
- Why-AI-is-real: Genuine audio deepfake detection (RawNet2 / AASIST / wav2vec2-based anti-spoofing). ML load-bearing.
- Why-not-obvious-low-competition: Audio anti-spoofing is hot, topical (2024–2026 surge in voice-cloning fraud), and overlooked by SIH teams chasing vision/LLM tropes. Low competition, high news relevance.
- Feasibility: Public anti-spoofing datasets (ASVspoof 2019/2024, WaveFake); solo builder can train a small classifier and demo detection latency on 5–10 sample audio clips.

**7. SIH26165 — Oil India: AI/NLP Engine to Detect Serious Injury & Fatality Precursors in Unsafe-Act / Near-Miss Reports**
- Why-AI-is-real: Real NLP — sequence/event extraction + classification on incident narratives to flag SIF precursors before incidents occur.
- Why-not-obvious-low-connection: Safety-domain NLP is invisible to generic AI; narrow, high-ROI use case. Likely low pick rate.
- Feasibility: Strong deck candidate — even a small synthetic corpus + a few-shot LLM classifier + a "what would have prevented this" reasoning module is a tight week-1 pitch.

**8. SIH26018 — MoRD: Intelligent Land Record Digitization and Validation System**
- Why-AI-is-real: Document-intelligence core — OCR on legacy handwritten deeds + entity extraction + cross-document validation against survey maps; ML/NLP are load-bearing, not a buzzword.
- Why-not-obvious-low-competition: Domain is unglamorous so most teams will skip it; a document-intelligence-focused builder (layout-aware OCR + Indic language models + entity linking) can own this space.
- Feasibility: LayoutLMv3 / Surya / Krutrim-OCR + Indic entity linker; deck can show one deed-to-structured-record walkthrough.

**9. SIH26188 — MHA: AI-Based Fake Identity & Document Screening System**
- Why-AI-is-real: Document forensics ML — forgery detection on PAN/Aadhaar/passport scans (printer-pattern, font, micro-texture, OCR cross-check).
- Why-not-obvious-low-competition: Genuinely niche; sits between computer vision and document-intelligence; few SIH teams will commit the depth required.
- Feasibility: Solo builder can pitch a multi-signal forgery-detection ensemble with a 4-image demo; training data is the bottleneck but a clear data-acquisition plan + open dataset fallback is deck-defensible.

**10. SIH26038 — MathWorks: Explainable AI for Diabetic Retinopathy Screening in Rural India**
- Why-AI-is-real: Real medical-imaging classification (fundus → DR grade) with mandatory XAI layer (Grad-CAM, attention maps); ML is the product.
- Why-not-obvious-low-competition: MathWorks brand + the XAI mandate (not just "AI for eyes") makes it sharper than the generic "AI for diabetic retinopathy" trope.
- Feasibility: Caveat — MathWorks tools (MATLAB/Simulink) likely expected. If team is open to MATLAB, deck is easy; otherwise frame as PyTorch + Captum-equivalent and propose MATLAB interop in week 2.

### Tier 3 — solid with caveats (deck-defensible, narrower competition)

**11. SIH26171 — ISRO: On-device Visual Perception for Light-weight Browser Agents**
- Why-AI-is-real: On-device CV pipeline that lets a browser agent "see" the screen — real edge-ML/perception engineering.
- Why-not-obvious-low-competition: Browser-agent space is hot in 2026 industry (Operator, Comet) but rarely seen in SIH; ISRO framing makes it distinctive.
- Feasibility: Solo builder can mock a browser-perception stack with a quantized YOLO/EfficientDet + DOM-fusion logic. Very demo-friendly on a single laptop.

**12. SIH26054 — DRDO: AI-Enabled Real-Time Digital Twin System for Health Monitoring, Fault Prediction and Mission Reliability of Aero Piston Engines (MALE UAVs)**
- Why-AI-is-real: Time-series fault prediction on telemetry; anomaly detection + RUL estimation. ML load-bearing.
- Why-not-obvious-low-competition: DRDO + UAV + digital twin narrows the audience; a clean LSTM/Transformer-based anomaly + RUL story beats generic IoT dashboards.
- Feasibility: Public C-MAPSS turbofan dataset (similar domain) lets a solo builder demo end-to-end without DRDO data. Deck can credibly show "telemetry in → fault flag + remaining-life estimate out."

**13. SIH26162 — NTRO: AI-Based Detection and Classification of Industrial Fires and Persistent Thermal Sources Using NASA FIRMS, OSM & Satellite Data**
- Why-AI-is-real: Multi-source fusion ML (thermal satellite + OSM infrastructure + persistence tracking) to classify industrial fires vs. persistent sources.
- Why-not-obvious-low-competition: FIRMS data is open; OSM gives spatial context; few SIH teams will fuse all three. Avoids the generic "predict cyclone / predict flood" cluster.
- Feasibility: Strong deck candidate — a small Flask/Streamlit app over FIRMS API + OSMnx is a one-week buildable demo.

**14. SIH26142 — NTRO: Deep Learning Based Super Resolution Mapping from Medium-Resolution Satellite Imageries**
- Why-AI-is-real: Real SR (super-resolution) CNN/ViT problem on satellite imagery — downscaling low-res to high-res land-cover maps.
- Why-not-obvious-low-competition: Generic SIH pick but tied to NTRO + SR-Map (not just pretty upscaling) — narrow framing narrows the competition. Slightly above the average "SR for satellite" trope.
- Feasibility: Public Sentinel-2 / Landsat pairs; ESRGAN/BasicSR fine-tune is solo-builder-feasible.

**15. SIH26009 — Ministry of Steel: Using AI/ML and Space Technology to Identify Manganese Reserves and Overcome Production Shortfalls**
- Why-AI-is-real: Mineral prospectivity mapping — spectral / geophysical / satellite feature engineering → ML classifier for reserve identification.
- Why-not-obvious-low-competition: Cross-domain (geology + remote sensing + ML) keeps the average SIH team away; mineral-target framing is far rarer than crop/land-cover.
- Feasibility: Open Sentinel-2 + hyperspectral (PRISMA/EnMAP) + published Manganese prospectivity studies give a credible architecture for a deck.

## Borderline / down-ranked but worth re-checking later

- **SIH26003** (Dementia Cognitive Gaming, MDoNER) — niche but software-only requires gamified neuropsych assessment; building a defensible cognitive model in 1 week is risky for a solo builder.
- **SIH26019** (National Digital Platform for Land Policy Research) — could be reframed as RAG over policy documents, but title reads as a generic platform; risk of generic-pitch trap.
- **SIH26073** (MoES AWS Anomaly Detection) — real time-series ML but extremely narrow and easy to overstate impact.
- **SIH26102** (MPLAD anomaly/fraud) — anomaly detection on scheme data is plausible but borders on generic "fraud AI" trope.
- **SIH26107 / SIH26108** (BIS Standards Assistant / Recommendation Engine) — RAG-friendly but the spec leans toward a generic chatbot-for-standards framing.
- **SIH26037** (MathWorks Adaptive Path Planning) — software-only but heavy on robotics/MATLAB; feasibility depends on MathWorks tool comfort.

## Genuine uncertainties flagged for the cross-check

1. **SIH26167 SatQuery AI vs. SIH26142 SR Mapping** — both are ISRO/NTRO satellite-ML; I rated SatQuery higher because VLM framing is fresher for SIH 2026, but a separate reviewer might prefer SR Mapping for simplicity. I'm not strongly committed to either order.
2. **MathWorks org-specific constraints (SIH26037, SIH26038)** — I assumed deck tooling is flexible; if the org specifically mandates MATLAB/Simulink, the feasibility line changes.
3. **AICTE Student Innovation rows (SIH26193–26209, software subset)** — these are open-topic and excluded from the active shortlist. If the team wants maximum flexibility to define their own problem, they should reconsider one AICTE slot instead of any of the 15 above.
4. **NTRO/MHA cyber rows (SIH26182–189, SIH26145–164)** — I treated these as down-ranked overcrowding-trope, but several are genuinely ML-heavy (e.g. SIH26182 crypto-wallet attribution, SIH26189 criminal network analysis). They are *not* in my top 15 because I expect very high competition from generic AI assistants. If a cross-check shows other AIs all skipped these, that's confirmation of the down-rank.
5. **MRPL SIH26117** is my #1 because it literally matches the team's documented background, but it is also the highest-friction pick for a deck round because the reviewer (MRPL) is refinery-specific. If the team prefers a "safer" deck reviewer, drop to SIH26045.

## What this shortlist is NOT claiming
- It is NOT a ranked final pick — only a Round 1 shortlist to cross-check with 3 other AIs.
- It is NOT a guarantee of winning — it is a deck-readiness filter for a solo builder.
- It deliberately sacrifices a few "obvious" picks (MoES weather, generic chatbots, traffic) that a generic AI assistant would default to.
