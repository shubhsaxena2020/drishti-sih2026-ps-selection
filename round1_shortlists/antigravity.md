# SIH 2026 Problem Statement Triage — Round 1 Shortlist (Antigravity)

**Target Profile:** Team DRISHTI (Solo builder Shubh — Python/FastAPI, React/Vite/Tailwind, Postgres/pgvector, Local LLM Serving, Document Intelligence, RAG; 4 non-technical presentation teammates).  
**Evaluation Scope:** All 220 problem statements from `01_full_ps_list.csv` (170 Software, 50 Hardware).  
**Round Context:** Screening round is **deck-only** (pitch deck + UI wireframes/system architecture). Fast-turnaround decision for same-day 8:00 PM submission deadline.

---

## 1. Triage Philosophy & Anti-Generic Filter

To prevent the common hackathon trap of selecting obvious, over-subscribed problem statements (where multiple generic AI tools recommend the exact same topics), the following categories were systematically **disqualified or down-ranked**:
1. **Weather & Disaster Nowcasting Clones (MoES / MDoNER):** 15+ nearly identical flood/rain/cyclone nowcasting PS (SIH26001, SIH26071, SIH26072, SIH26077, SIH26084, SIH26085, SIH26192) that hundreds of teams pick with generic Kaggle weather datasets.
2. **Generic Chatbots & Citizen Portals:** Basic RAG chatbots for citizen schemes or weather queries (SIH26068 WeatherGPT, SIH26092 Scheme Matching, SIH26107 BIS Chatbot) which lack technical defensibility.
3. **Kaggle-Trope Crop / Livestock Disease Classifiers:** (SIH26128, SIH26131) Standard CNN leaf/animal photo classifiers saturated by past hackathon solutions.
4. **Generic Traffic Optimization & Crowd Monitoring:** (SIH26127, SIH26137, SIH26187) Generic CCTV vehicle tracking and route optimization.
5. **Open Student Innovation Buckets:** (SIH26193–SIH26209) High ambiguity, lack of dedicated ministry problem-owner buy-in.

---

## 2. Top 14 Ranked Problem Statement Shortlist

| Rank | PS Number | Organization | Theme | Problem Statement Title |
|:---:|:---:|:---|:---|:---|
| **1** | **SIH26117** | Mangalore Refinery and Petrochemicals Limited (MRPL) | Smart Automation | Sovereign On-Premise Agentic AI Workbench using Open-Weight Multimodal LLMs for Confidential Industrial Work |
| **2** | **SIH26100** | Ministry of Petroleum & Natural Gas | Smart Automation | AI-Powered Integrated Bid Compliance Verification Platform for GeM Procurement |
| **3** | **SIH26034** | Ministry of Consumer Affairs, Food & Public Distribution | Agriculture, FoodTech & Rural Development | Software System to check compliance of Packaged Commodities under Legal Metrology(Packaged Commodities) Rules, 2011 by scanning products, images and labels |
| **4** | **SIH26182** | Ministry of Home Affairs | Blockchain & Cybersecurity | Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual Asset Service Providers (VASPs) through Blockchain Intelligence APIs |
| **5** | **SIH26165** | Oil India Limited | Miscellaneous | AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in OIL's Unsafe-Act/Unsafe-Condition and Near-Miss Reports |
| **6** | **SIH26167** | Indian Space Research Organisation (ISRO) | Space Technology | SatQuery AI - An Interactive Vision-Language Assistant for Multimodal Remote Sensing Image Analysis through Text Queries |
| **7** | **SIH26099** | Ministry of Petroleum & Natural Gas | Smart Automation | AI-Driven Standardization and Harmonization of Material Codes Across CPSEs |
| **8** | **SIH26188** | Ministry of Home Affairs | Miscellaneous | AI-Based Fake Identity & Document Screening System |
| **9** | **SIH26184** | Ministry of Home Affairs | Blockchain & Cybersecurity | Development of a Predictive Analytics Framework for Cybercrime Complaints to Forecast Likely Cash Withdrawal Locations in Advance |
| **10** | **SIH26155** | National Technical Research Organisation (NTRO) | Blockchain & Cybersecurity | AI-Driven Multi-Vendor Network Security Compliance Auditor |
| **11** | **SIH26104** | All India Council for Technical Education (AICTE) | Miscellaneous | AI-Powered Real-Time Detection and Prevention of Voice Cloning Impersonation Attacks |
| **12** | **SIH26121** | Oil India Limited | Smart Automation | eRTMAC-NWIS (Nearby Wells Intelligence System): An AI-Powered Offset Well Knowledge and Decision Support Platform for Drilling Operations |
| **13** | **SIH26045** | Ministry of Ayush | Toys & Games | IP-SAKTI Sahayak: A multilingual, RAG-based (source-cited) AI assistant for Intellectual Property and regulatory guidance in Ayurveda |
| **14** | **SIH26006** | Ministry of Steel | Transportation & Logistics | Development of an Intelligent Freight Forecasting Model for Optimized Vessel Chartering and Bulk Cargo Procurement |

---

## 3. Detailed Breakdown of Ranked Candidates

### Rank 1: SIH26117 (MRPL)
* **Title:** Sovereign On-Premise Agentic AI Workbench using Open-Weight Multimodal LLMs for Confidential Industrial Work
* **Why AI is real:** Air-gapped, quantized multi-modal LLM/VLM orchestration (DeepSeek, Qwen-2.5-VL, Llama-3.2), local vector embeddings (BGE-M3/pgvector), and deterministic agentic tool execution over complex engineering schematics (P&IDs) and telemetry data.
* **Why not obvious / low competition:** Generic teams default to cloud API wrappers (OpenAI/Gemini); an air-gapped sovereign on-prem agentic workbench with strict hardware constraints frightens away 95% of competitors who lack local model serving experience.
* **Feasibility Note:** Outstanding pitch deck narrative highlighting data sovereignty, local inference latency/quantization (llama.cpp/vLLM), and an intuitive multimodal schematic troubleshooting workbench.

---

### Rank 2: SIH26100 (Ministry of Petroleum & Natural Gas)
* **Title:** AI-Powered Integrated Bid Compliance Verification Platform for GeM Procurement
* **Why AI is real:** Demands hybrid document parsing (Docling/LayoutLM), semantic clause-by-clause compliance extraction, cross-document matrix verification (vendor technical bids vs tender specs), and hallucination-resistant grounding.
* **Why not obvious / low competition:** Public procurement compliance sounds unglamorous to generic hackathon participants chasing flashy consumer apps, resulting in very low competition despite huge PSU procurement stakes.
* **Feasibility Note:** Direct match for FastAPI + pgvector + Docling + local LLM pipeline; deck can showcase an automated red-flag compliance matrix with exact source-page bounding boxes.

---

### Rank 3: SIH26034 (Ministry of Consumer Affairs, Food & Public Distribution)
* **Title:** Software System to check compliance of Packaged Commodities under Legal Metrology(Packaged Commodities) Rules, 2011 by scanning products, images and labels.
* **Why AI is real:** Requires fine-grained spatial OCR and multi-modal VLM parsing to detect packaging text hierarchy (MRP, net weight, expiry, font size aspect ratios) and validate against rigid legal metrology rulebooks.
* **Why not obvious / low competition:** Generic teams build toy e-commerce scanners or barcode readers; strict regulatory verification against statutory legal metrology mandates creates a highly defensible, uncrowded problem.
* **Feasibility Note:** Extremely visual pitch deck showcasing real packaging photos with automated bounding-box compliance overlays, font-size ratio verifications, and instant violation notice generation.

---

### Rank 4: SIH26182 (Ministry of Home Affairs)
* **Title:** Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual Asset Service Providers (VASPs) through Blockchain Intelligence APIs
* **Why AI is real:** Relies on Graph Neural Networks (GNNs) and graph-traversal clustering algorithms to identify transaction topologies, peeling chains, mixer hops, and correlate unhosted wallet flows into known exchange deposit clusters.
* **Why not obvious / low competition:** Casual teams avoid blockchain forensics due to domain complexity or mistake it for generic Web3 dApp development, leaving crypto-intelligence an exclusive, high-relevance domain for law enforcement.
* **Feasibility Note:** Pitch deck can feature interactive multi-hop transaction tracing graphs, risk-attribution scorecards, and an automated Section 91 law-enforcement notice generator for Indian crypto exchanges.

---

### Rank 5: SIH26165 (Oil India Limited)
* **Title:** AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in OIL's Unsafe-Act/Unsafe-Condition and Near-Miss Reports
* **Why AI is real:** Needs specialized domain NLP to parse short, unstructured, jargon-heavy field incident reports, extract causal factor graphs, and classify latent SIF precursors using Heinrich/precursor safety taxonomies.
* **Why not obvious / low competition:** Industrial occupational safety (HSE) reporting is virtually invisible to hype-driven teams, giving this critical upstream oil & gas problem near-zero competition.
* **Feasibility Note:** Highly doable solo build: domain-specific text classifier + few-shot LLM extractor mapped to a real-time risk severity matrix and predictive incident dashboard.

---

### Rank 6: SIH26167 (ISRO)
* **Title:** SatQuery AI - An Interactive Vision-Language Assistant for Multimodal Remote Sensing Image Analysis through Text Queries
* **Why AI is real:** Requires Remote Sensing Vision-Language Models (RS-VLMs) fine-tuned for geospatial imagery, multi-spectral alignment, and zero-shot natural language bounding-box/segmentation grounding.
* **Why not obvious / low competition:** ISRO PS are prestigious, but while most teams default to toy satellite classification scripts, positioning this as an interactive conversational grounding agent (text-to-geospatial mask) creates an elite technical wedge.
* **Feasibility Note:** Deck can demonstrate a slick interactive Leaflet/MapLibre map interface powered by vision-language grounding queries (e.g., "locate all newly constructed unpaved roads and water bodies").

---

### Rank 7: SIH26099 (Ministry of Petroleum & Natural Gas)
* **Title:** AI-Driven Standardization and Harmonization of Material Codes Across CPSEs
* **Why AI is real:** Combines dense semantic embeddings, hierarchical clustering, cross-taxonomy entity resolution (MESC, NATO, SAP, custom PSU codes), and LLM-guided canonical taxonomy synthesis over noisy engineering item descriptions.
* **Why not obvious / low competition:** Material Master Data Harmonization sounds purely administrative to beginner teams, yet it solves an ongoing multi-billion rupee procurement redundancy problem across PSUs (ONGC, IOCL, GAIL).
* **Feasibility Note:** Clean architecture utilizing pgvector cosine similarity + fuzzy token matching + LLM deduplication engine with clear before-and-after catalog consolidation metrics in the deck.

---

### Rank 8: SIH26188 (Ministry of Home Affairs)
* **Title:** AI-Based Fake Identity & Document Screening System
* **Why AI is real:** Requires multi-tiered digital forensics: Error Level Analysis (ELA), frequency-domain artifact detection, font kerning consistency, metadata forgery checks, and cross-field OCR verification on Aadhaar/PAN/Passports.
* **Why not obvious / low competition:** Generic teams build standard OCR or basic face-match selfie apps; focusing on sub-pixel image forensics, tamper heatmaps, and cryptographic cross-checks elevates this into a serious anti-fraud platform.
* **Feasibility Note:** High visual punch in the pitch deck showing forgery heatmap overlays (spliced text, altered DOBs, swapped photos) and automated trust score breakdowns.

---

### Rank 9: SIH26184 (Ministry of Home Affairs)
* **Title:** Development of a Predictive Analytics Framework for Cybercrime Complaints to Forecast Likely Cash Withdrawal Locations in Advance
* **Why AI is real:** Leverages spatio-temporal graph modeling and anomaly detection across 1930 portal cybercrime complaints, bank mule transfer chains, and time-lag distributions to predict ATM/CSP withdrawal hotspots.
* **Why not obvious / low competition:** Most teams build generic phishing-site scanners or basic reporting portals; tackling the actual operational money-mule cash-out bottleneck provides immediate law-enforcement value.
* **Feasibility Note:** Pitch deck can showcase real-time complaint ingestion, mule transaction velocity scoring, and geospatial hotspot heatmaps for proactive police patrol dispatch.

---

### Rank 10: SIH26155 (National Technical Research Organisation - NTRO)
* **Title:** AI-Driven Multi-Vendor Network Security Compliance Auditor
* **Why AI is real:** Demands AST/grammar parsing of multi-vendor firewall and router configs (Cisco, Juniper, Palo Alto, Fortinet) combined with graph-based attack path modeling and LLM compliance reasoning against CIS/NIST benchmarks.
* **Why not obvious / low competition:** NTRO's defense branding and network configuration parsing scare away superficial teams who prefer easy web apps, ensuring very low hackathon competition.
* **Feasibility Note:** Tree-sitter/regex config parser + graph traversal for ACL rule conflict detection + local LLM audit summary generator, presented with attack-surface network diagrams.

---

### Rank 11: SIH26104 (AICTE)
* **Title:** AI-Powered Real-Time Detection and Prevention of Voice Cloning Impersonation Attacks
* **Why AI is real:** Utilizes acoustic feature extraction (LFCC/MFCC), spectral artifact classification (RawNet2/AASIST architectures), and phase-inconsistency detection to distinguish synthetic neural speech vocoders from human voice in real time.
* **Why not obvious / low competition:** While deepfake detection is popular, 95% of teams do image/video face swaps; real-time low-latency audio deepfake detection for telephony scam prevention ("digital arrest" scams) is a high-demand, focused niche.
* **Feasibility Note:** Deck can present low-latency (<250ms) inference pipelines, audio spectrogram feature visualizers, and an anti-impersonation mobile/VoIP call shield mockup.

---

### Rank 12: SIH26121 (Oil India Limited)
* **Title:** eRTMAC-NWIS (Nearby Wells Intelligence System): An AI-Powered Offset Well Knowledge and Decision Support Platform for Drilling Operations
* **Why AI is real:** Employs spatio-temporal multimodal RAG over Daily Drilling Reports (DDRs), lithology mud logs, wellbore directional profiles, and incident histories to recommend optimal drilling parameters and risk alerts.
* **Why not obvious / low competition:** Specialized drilling engineering terminology acts as a massive natural filter against generic hackathon teams, leaving an open field for a high-depth engineering solution.
* **Feasibility Note:** Spatio-temporal vector indexing over well logs + RAG Q&A + parameter lookup charts with interactive wellbore trajectory 3D/2D visualization in deck.

---

### Rank 13: SIH26045 (Ministry of Ayush)
* **Title:** IP-SAKTI Sahayak: A multilingual, RAG-based (source-cited) AI assistant for Intellectual Property and regulatory guidance in Ayurveda
* **Why AI is real:** Requires a hallucination-free legal Graph-RAG system linking Indian Traditional Knowledge Digital Library (TKDL), patent acts (Section 3p), WIPO/USPTO/EPO prior-art databases, and multilingual Sanskrit/Ayurvedic ontologies.
* **Why not obvious / low competition:** Generic teams see "Ayush" and build basic lifestyle chatbots; focusing squarely on the complex international bio-piracy defense and patent opposition workflow creates a distinct, serious product.
* **Feasibility Note:** Graph-RAG with strict verbatim legal chunk attribution, prior-art patent similarity scoring, and multilingual legal query assistant.

---

### Rank 14: SIH26006 (Ministry of Steel)
* **Title:** Development of an Intelligent Freight Forecasting Model for Optimized Vessel Chartering and Bulk Cargo Procurement
* **Why AI is real:** Combines multivariate time-series forecasting (Temporal Fusion Transformers on Baltic Dry Index, fuel, commodity indices, weather/geopolitical risk) with mixed-integer linear programming (MILP) for charter scheduling.
* **Why not obvious / low competition:** Bulk maritime shipping logistics is rarely touched by student hackathons (who default to urban cab routing), making this high-impact supply chain problem virtually uncontested.
* **Feasibility Note:** TFT forecasting model + interactive vessel charter route and cost optimization dashboard for steel PSU procurement directors.

---

## 4. Synthesis & Recommendations for Team DRISHTI

1. **Top Recommendation (Tier 1 Pick):** **`SIH26117` (MRPL - Sovereign On-Premise Agentic AI Workbench)**  
   * **The Winning Angle:** Directly capitalizes on Shubh's local LLM serving, RAG, and document parsing stack. Air-gapped enterprise sovereignty is the exact industry trend of 2026, and no generic hackathon team with OpenAI API keys can compete against a well-articulated local open-weight architecture in the deck.
2. **Strong Alternative 1 (High Defensibility & Visual Deck):** **`SIH26100` (MoPNG - GeM Bid Compliance)** or **`SIH26034` (Consumer Affairs - Legal Metrology Scanner)**  
   * Both provide instant visual clarity in the screening deck (side-by-side compliance grids, bounding-box overlays, clear pass/fail audit trails) with zero competition from generic teams.
3. **Strong Alternative 2 (Law Enforcement / High Prestige):** **`SIH26182` (MHA - Crypto VASP Attribution)** or **`SIH26167` (ISRO - SatQuery AI)**  
   * Gives instant evaluator respect and solves critical national infrastructure problems with sophisticated graph/multimodal AI architectures.
