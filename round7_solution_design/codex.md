# DRISHTI Deep Research: SIH26090 Solution Design

Date: 2026-08-22  
Problem statement: SIH26090, Software category, Ministry of Social Justice and Empowerment (MoSJE)  
Team fit assumed: solo full-stack + AI/ML builder using React/Vite/Tailwind, Python/FastAPI, Postgres/pgvector, llama.cpp/local LLMs, RAG, OCR/NLP/document intelligence.

## 1. Official Problem Statement Capture

### Source status

Primary source checked: [Smart India Hackathon 2026 Problem Statements](https://sih.gov.in/sih2026PS). The SIH page is a large table with Bootstrap/DataTables modals. A direct HTML fetch from the official URL contains the modal `ViewProblemStatement26090`, so the official page itself was sufficient. I also found a third-party mirror at [Amity Internal Hackathon problem bank](https://amityhackathon.vercel.app/problems), but I treat that only as corroboration, not authority.

Copyright/compliance note: I verified the official text, but I am not reproducing the complete official description verbatim here. The official source is linked above, and the exact modal can be found in the page HTML under `ViewProblemStatement26090`. Short official phrases verified from the page include: "AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized Artisans", "AI Image Enhancer & Studio", "Multilingual Auto-Cataloger", and "Dynamic Pricing Assistant".

### Official fields observed

| Field | Observed value |
|---|---|
| Problem Statement ID | 26090 |
| PS Number | SIH26090 |
| Title | AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized Artisans |
| Organization | Ministry of Social Justice and Empowerment (MoSJE) |
| Department | Department of Social Justice and Empowerment |
| Category | Software |
| Theme | Miscellaneous |
| Dataset Link | Blank on the official modal |
| Youtube Link / Contact info | Blank on the official modal |

### Official requirement, source-grounded summary

The official statement frames the target users as marginalized micro-entrepreneurs, artisans, and weavers who get government support and temporary sales exposure through exhibitions, cluster programs, and fairs such as Shilp Samagam, Surajkund Mela, and Dilli Haat. The gap is that these channels do not give continuous digital market access, and artisans often lack the digital literacy, language fluency, photography skill, pricing knowledge, and cataloging skill needed for modern commerce.

The requested product is an AI-powered cross-platform mobile app with a scalable backend, built for low-literacy users with minimalist responsive UX. Core capabilities are product-photo improvement, voice-based multilingual catalog generation, translation into English/Hindi, SEO-style descriptions, and ML-assisted price suggestions using product image, description, market trends, and raw material costs. Impact goals are continuous sales access, reduced e-commerce entry barriers, improved digital literacy, and increased income.

## 2. The Real Underlying Problem

### Who "marginalized artisans" likely means in practice

For this sponsor, the term should not be read as a generic "handicraft sellers" category. MoSJE's own Shilp Samagam material identifies beneficiaries from Scheduled Castes, Backward Classes, Safai Mitra/Safai Karamchari communities, De-notified, Nomadic and Semi-nomadic Tribes, Divyangjan communities, women SHGs, and related economically vulnerable groups. PIB's 2026 Shilp Samagam coverage says MoSJE implements schemes for SCs, OBCs, Safai Karamcharis, Divyangjans, DNT/NT/SNT communities, senior citizens, and transgender communities, and describes fairs as direct marketing platforms for artisans and beneficiaries from these sections: [PIB, Shilp Samagam 2026](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2233191&lang=3&reg=3). A 2025 Bengaluru Shilp Samagam report similarly mentions women from SHGs, differently-abled individuals, and safai karamcharis across 13 states: [PIB, Bengaluru Shilp Samagam 2025](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2164300).

There is also overlap with broader traditional artisan schemes. PM Vishwakarma covers 18 traditional trades including carpenter, boat maker, metal artisan, locksmith, goldsmith, potter, sculptor/stone worker, cobbler/footwear artisan, basket/mat/broom maker, toy maker, garland maker, tailor, and fishing net maker: [PIB, PM Vishwakarma 2026](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2291931). PM Vishwakarma explicitly includes digital transaction incentives and marketing support including quality certification, branding, e-commerce linkage, trade fairs, and publicity: [PM Vishwakarma official site](https://pmvishwakarma.gov.in/) and [PIB scheme features](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1959098).

Handloom and handicraft scale matters for judging. The 4th All India Handloom Census is cited by PIB as 31.45 lakh handloom households and 35.22 lakh weavers/allied workers: [PIB, handloom cottage industry](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2148300&lang=2&reg=48). IBEF describes handicrafts as employing over 6.4 million artisans, with women forming around 64% of the workforce: [IBEF handicrafts industry](https://www.ibef.org/exports/handicrafts-industry-india).

### Current selling process and channels

Physical-market route: Artisans often sell through melas, haats, exhibitions, NGOs, state emporia, cooperatives, master weavers, middlemen, and occasional government-supported events. Shilp Samagam is a relevant MoSJE example. PIB says TULIP was launched at Shilp Samagam 2024 to give marginalized artisans e-marketing/global exposure: [PIB, TULIP launch](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2070951). This validates the official SIH framing: the government already knows physical fairs are useful but intermittent.

GeM route: Government e-Marketplace has onboarded artisans and weavers for direct sales to government departments. PIB reported 28,374 artisans and 1,49,422 weavers registered by 30 Aug 2021, with Handicraft Service Centres and Weaver Service Centres trained for onboarding: [PIB, GeM artisans/weavers](https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=1756422). GeM's SARAS Collection connects rural SHG products to government buyers; the first phase had 913 SHGs and 442 products onboarded: [PIB, SARAS on GeM](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1620881).

ONDC route: ONDC is not a marketplace but an open network. Its official site says Seller Network Participants connect sellers to the network, digitize catalogues, disperse payments, and train sellers in e-commerce best practices: [ONDC official](https://ondc.org/) and [roles page](https://www.ondc.org/roles-you-can-play/). The MSME TEAM scheme targets SMEs, SHGs, FPOs, artisans, rural entrepreneurs, and local retailers through ONDC, supporting digital literacy, cataloguing, onboarding, account management, logistics, packaging material, and design: [PIB, ONDC inclusive e-commerce](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2204664), [PIB, ONDC revolutionizes e-commerce](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2146920&lang=2&reg=3), and [ONDC MSME TEAM page](https://www.ondc.org/msme-team-scheme/).

Private-marketplace route: Amazon Karigar offers lower referral fees, 9-week account management support, imaging/cataloguing support, and storefront placement: [Amazon Karigar seller page](https://sell.amazon.in/grow-your-business/amazon-karigar). Flipkart Samarth, launched in 2019, targets artisans, weavers, SHGs, women, rural entrepreneurs, and micro-enterprises; Flipkart says it supports over 10 lakh livelihoods: [Flipkart Samarth](https://stories.flipkart.com/flipkart-samarth-artisans-weavers-small-businesses). The Ministry of Rural Development signed an MoU with Flipkart Samarth for SHG producers, artisans, weavers, and craftsmen to access national markets: [PIB, MoRD-Flipkart MoU](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1776789).

Dedicated craft/SHG platforms: Indiahandmade is a Ministry of Textiles/Digital India Corporation marketplace for handloom and handicraft products, including GI-tagged and ODOP items: [PIB, Indiahandmade](https://www.pib.gov.in/FactsheetDetails.aspx?ModuleId=16&NoteId=150719&id=150719&lang=1&reg=35). eSARAS is the official DAY-NRLM marketplace for women SHG products and federations: [PIB, eSARAS](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2279692&lang=1&reg=3), [Digital India eSARAS](https://www.digitalindia.gov.in/initiative/saras-aajeevika-esaras/).

### Why existing efforts have not fully solved it

1. Listing is not selling. Amazon Karigar, Flipkart Samarth, GeM, Indiahandmade, eSARAS, and ONDC reduce access barriers, but they still need a seller to produce a good catalog, manage stock, package correctly, respond to orders, handle returns, and price sensibly. The operational burden moves from middleman to artisan unless there is a durable assistant layer.

2. Cataloging is the central bottleneck. ONDC itself assigns seller apps responsibility for digitizing catalogues and training sellers. MSME TEAM separately funds cataloguing, onboarding, logistics, packaging, and design. That is strong evidence that the missing capability is not simply "another store", but affordable last-mile catalog and operations support.

3. Generic marketplaces flatten craft value. Rest of World's reporting on Amazon Karigar in Kutch found artisans saying the program did not distinguish handmade products from mass-produced alternatives, and that stock, photography, packaging, returns, and discount expectations made the platform misfit for handmade goods: [Rest of World, Amazon Karigar](https://restofworld.org/2024/amazon-karigar-india-handicraft-makers/). This is not proof the entire program fails everywhere, but it is strong qualitative evidence that generic marketplace UX and algorithms can underserve craft authenticity.

4. Inventory models are misaligned. Many artisans produce small batches or made-to-order goods. E-commerce expects available stock, predictable fulfillment, standardized variants, and repeatable SKUs. Handmade variation becomes a liability unless represented as batch-level inventory, production lead time, and acceptable natural variation.

5. Trust and provenance are weak. Buyers need confidence that an item is genuinely handmade, GI-linked, ODOP-linked, artisan-made, or community-made. Existing platforms often have storefront labels, but not product-level provenance, process evidence, maker story, craft taxonomy, and explainable pricing tied together.

6. Pricing is not just "market average". Handmade pricing must combine raw material cost, labor time, skill premium, craft rarity, shipping/packaging, platform commission, returns risk, and comparable-market signals. Most small sellers do not have tooling for this. Dynamic pricing that blindly undercuts market price would harm artisans; pricing must defend fair margins.

7. Language and literacy gaps remain after onboarding. ONDC Academy and similar training materials help, but a low-literacy seller needs in-flow assistance: voice-first capture, local language explanations, icon-based workflows, and field-by-field validation while creating a listing.

8. Government and NGO systems are fragmented. MoSJE/TULIP, PM Vishwakarma, GeM, eSARAS, Indiahandmade, ONDC, state boards, NGOs, and private marketplaces each have different onboarding, catalog schemas, KYC, and export formats. A product that maps one artisan's product data into many channel formats is more valuable than one more isolated marketplace.

## 3. Product Vision: DRISHTI ArtisanOS

The strongest interpretation of SIH26090 is not "make an AI catalog app". It is a seller operating system for marginalized artisans that turns a raw voice note plus rough phone photos into channel-ready commerce assets, provenance, pricing, and buyer linkage.

### Product thesis

DRISHTI ArtisanOS should be an offline-first mobile/PWA + backend platform with four layers:

1. Capture layer: voice, guided camera, product dimensions, material, craft, production capacity, location, and artisan identity.
2. Intelligence layer: image enhancement, OCR/document parsing, ASR, translation, craft-aware RAG, structured catalog generation, price recommendations, and quality checks.
3. Commerce layer: export-ready listings for ONDC seller apps, GeM/SARAS-style CSV, Indiahandmade/eSARAS-style catalog packs, WhatsApp Business catalogs, and B2B buyer/RFQ packs.
4. Governance layer: MoSJE/NGO/admin dashboards for adoption, income, catalog quality, scheme linkage, fulfillment health, and impact measurement.

### User roles

Artisan seller: captures products, hears local-language guidance, approves listing text/pricing, tracks orders, stock, and payout status.

Cluster facilitator/NGO field worker: helps onboard many sellers, bulk-verifies identity, reviews generated catalogs, approves provenance claims, and fixes edge cases.

B2B/government buyer: searches verified artisan catalogs by craft, geography, community group, price band, capacity, GI/ODOP tag, and lead time.

MoSJE/state admin: monitors clusters, sales linkage, failed catalog reasons, digital-literacy progress, and scheme-impact metrics.

### Core workflow

1. Guided product capture: The app asks for 3-5 photos. On device or server, it checks blur, lighting, crop, occlusion, background clutter, and whether the full object is visible. It gives visual prompts rather than long instructions.

2. AI studio: Background removal with [rembg](https://github.com/danielgatis/rembg) or [BRIA RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0); object masks with [SAM 2](https://github.com/facebookresearch/sam2); lighting/white-balance correction with OpenCV; standard e-commerce exports like square white background, transparent PNG, lifestyle mock crop, and detail closeups. The app stores before/after images for audit.

3. Visual understanding: Use [Qwen2.5-VL](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct), [Florence-2](https://huggingface.co/microsoft/Florence-2-large), or a smaller VLM to detect object type, material cues, color, pattern, visible defects, and likely category. Output must be JSON with confidence scores, not free text.

4. Voice-first cataloging: Artisan records a regional-language voice note. ASR uses [AI4Bharat IndicConformer](https://github.com/AI4Bharat/IndicConformerASR) for Indian languages, with [whisper.cpp](https://github.com/ggerganov/whisper.cpp) or faster-whisper as fallback where needed. Translation uses [AI4Bharat IndicTrans2](https://github.com/AI4Bharat/IndicTrans2). The app generates English and Hindi drafts plus the original-language draft.

5. Craft-aware RAG: Build a local knowledge base of craft categories, GI-tag records, ODOP references, PM Vishwakarma trade taxonomy, textile/handicraft terminology, material care instructions, GeM/ONDC category schemas, and safe claim rules. Store embeddings in [pgvector](https://github.com/pgvector/pgvector) using [BGE-M3](https://huggingface.co/BAAI/bge-m3) or [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B). Retrieval prevents hallucinated claims like fake GI tags or unsupported material names.

6. Local LLM listing generator: Serve a small model through [llama.cpp](https://github.com/ggml-org/llama.cpp) for offline or low-cost inference. Candidate models should be tested empirically; likely starting points are Qwen2.5/3 small instruct variants or Phi small models. The generator emits schema-validated product data: title, bullet points, description, tags, category, dimensions, care instructions, shipping notes, variation tolerance, and buyer-facing story. Use Pydantic/JSON Schema validation in FastAPI.

7. Dynamic pricing assistant: Combine four signals:
   - Cost floor: material, labor hours, helper cost, packaging, logistics, platform fee, target margin.
   - Comparable listings: public/partner product feeds, Amazon Reviews 2023 metadata with price/image/descriptions ([McAuley Lab](https://amazon-reviews-2023.github.io/)), Amazon Berkeley Objects for catalog-image metadata ([ABO dataset](https://amazon-berkeley-objects.s3.amazonaws.com/index.html), [AWS registry](https://registry.opendata.aws/amazon-berkeley-objects/)), and handmade/category-specific scraped data only where terms permit.
   - Product similarity: multimodal embedding nearest neighbors from image + text.
   - Market and capacity: lead time, uniqueness, festival season, stock count, bulk-order discount, and repeatability.

   Output should be a price range, not one magic number: floor price, recommended retail, B2B bulk price, and confidence. It must explain which factors drove the recommendation.

8. Market linkage hub: Do not depend on becoming an ONDC participant during the hackathon. Build export adapters:
   - ONDC seller-app catalog JSON mapped to retail taxonomies, with future integration via [ONDC protocol specs](https://github.com/ONDC-Official/ONDC-Protocol-Specs), [developer resources](https://resources.ondc.org/tech-resources), and [ONIX](https://www.ondc.org/onix/).
   - GeM/SARAS-style CSV and image pack for facilitator upload.
   - Indiahandmade/eSARAS catalog pack.
   - WhatsApp share card and QR code for immediate direct sales.
   - B2B PDF/HTML line sheet for bulk buyers, hotels, boutiques, CSR procurement, state emporia, and government buyers.

9. Provenance and authenticity: Each product gets a digital product passport with artisan profile, cluster, craft process, materials, production time, images of work-in-progress if available, verifier identity, and QR code. This directly addresses the "mass-produced items look the same online" problem.

10. Operations after listing: Inventory can be "ready stock", "made-to-order", or "batch limited". The app tracks lead time, reserved quantity, packaging checklist, courier pickup, buyer messages, returns, and payout notes. For low-literacy sellers, every state is voice-readable and icon-led.

### Architecture

Frontend:

- React + Vite + Tailwind as a responsive PWA.
- Capacitor or React Native wrapper only if native camera/audio/background upload becomes necessary.
- Offline-first local queue using IndexedDB; background sync for photos/audio when network returns.
- Guided capture UI: icon-heavy, local-language labels, high-contrast buttons, no dense forms.

Backend:

- FastAPI API gateway with Pydantic schemas and OpenAPI docs.
- Postgres as the system of record; pgvector for product/craft/search embeddings.
- Object storage via MinIO or S3-compatible storage for images/audio/documents.
- Redis + Celery/RQ/Dramatiq for async jobs: OCR, ASR, translation, VLM, background removal, price batch jobs.
- Worker containers with optional GPU. CPU fallback paths are important for demo credibility.
- Audit log table for every AI-generated field: model, prompt version, inputs, output, confidence, human approval.

AI services:

- Image service: OpenCV quality checks, rembg/RMBG, SAM 2 mask refinement, VLM attribute extraction.
- Speech service: IndicConformer ASR, language ID, translation via IndicTrans2.
- RAG service: BGE-M3 or Qwen3 embeddings, pgvector hybrid search, reranker optional.
- LLM service: llama.cpp OpenAI-compatible local server for generation; strict JSON output and retry-on-validation-fail.
- Pricing service: nearest-neighbor comparables, rules model, gradient boosting/regression baseline, confidence intervals.

Data model essentials:

- `artisan_profile`: identity, scheme linkage, community category only if consented and needed, language, cluster, bank/payout status.
- `product_capture_session`: raw media, capture quality, extracted attributes, review state.
- `product_listing`: approved title, descriptions, category, dimensions, images, tags, variants, inventory mode.
- `pricing_recommendation`: costs, comps, model output, confidence, accepted price.
- `channel_export`: target channel, schema version, payload, export status, errors.
- `provenance_passport`: craft facts, verifier, evidence assets, QR token.
- `impact_event`: listing created, export, buyer inquiry, order, repeat order, income delta.

### Open-source tools and datasets that make it buildable

| Capability | Practical starting point | Source |
|---|---|---|
| Local LLM serving | llama.cpp with OpenAI-compatible HTTP server | [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Vector DB | Postgres + pgvector | [pgvector](https://github.com/pgvector/pgvector) |
| Background removal | rembg/U2Net or BRIA RMBG-2.0 | [rembg](https://github.com/danielgatis/rembg), [RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0) |
| Object masks | SAM 2 | [Meta SAM 2](https://github.com/facebookresearch/sam2) |
| Product visual caption/attribute extraction | Qwen2.5-VL or Florence-2 | [Qwen2.5-VL](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct), [Florence-2](https://huggingface.co/microsoft/Florence-2-large) |
| Indic ASR | IndicConformer | [AI4Bharat IndicConformer](https://github.com/AI4Bharat/IndicConformerASR) |
| Indic translation | IndicTrans2 | [AI4Bharat IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) |
| OCR/doc parsing | PaddleOCR or Tesseract; Surya for richer layout if license/fit works | [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), [Tesseract](https://github.com/tesseract-ocr/tesseract), [Surya](https://github.com/datalab-to/surya) |
| Multilingual embeddings | BGE-M3 or Qwen3-Embedding | [BGE-M3](https://huggingface.co/BAAI/bge-m3), [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) |
| Product-image metadata training/evaluation | ABO, Amazon Reviews 2023, Stanford Online Products, DeepFashion/DeepFashion2 | [ABO](https://registry.opendata.aws/amazon-berkeley-objects/), [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/), [Stanford Online Products](https://cvgl.stanford.edu/projects/lifted_struct/), [DeepFashion](https://mmlab.ie.cuhk.edu.hk/projects/DeepFashion.html), [DeepFashion2](https://github.com/switchablenorms/deepfashion2) |
| ONDC integration direction | Beckn/ONDC protocol specs, ONIX | [ONDC Protocol Specs](https://github.com/ONDC-Official/ONDC-Protocol-Specs), [ONDC protocol extension](https://github.com/ONDC-Official/protocol-network-extension), [ONIX](https://www.ondc.org/onix/) |

### What would impress SIH judges

The demo should prove depth, not just AI text generation:

1. Start with a poor phone photo and a Hindi/regional-language voice note.
2. Show the app rejecting blur or bad crop, then generating a clean e-commerce image set.
3. Extract attributes from image plus speech, with confidence badges and editable fields.
4. Generate English/Hindi/local-language catalog copy with RAG citations for craft terminology and no unsupported GI claims.
5. Produce a price recommendation with a cost floor, comparable range, platform-fee impact, and bulk price.
6. Export the same approved product into ONDC-like JSON, GeM/SARAS CSV, WhatsApp card, and B2B line sheet.
7. Show a cluster admin dashboard: catalog quality score, listing approval queue, products needing better photos, expected revenue, sales/inquiry funnel, and scheme-impact view.
8. Show offline behavior: create listing offline, sync later, preserve media queue and job states.
9. Show provenance passport QR: artisan story, craft process, verifier, product care, and buyer trust page.

### Evaluation plan

Catalog quality:

- Human rubric: title clarity, material accuracy, dimensions completeness, no hallucinated claims, buyer usefulness.
- Automated checks: schema validity, missing-field rate, unsupported-claim detector, language quality.

Image quality:

- Blur score, exposure score, object coverage, background-removal mask quality, generated export dimensions.
- Human before/after rating with artisans or facilitators.

Language:

- ASR word error rate on a small collected test set per target language.
- Translation adequacy/fluency review by bilingual volunteers.
- Track edit distance between AI draft and human-approved final listing.

Pricing:

- Price recommendation accepted rate.
- Margin floor violations.
- Mean absolute percentage error against known catalog prices where comparable data exists.
- Confidence calibration: low-confidence cases should actually need human edits.

Adoption:

- Time to create first listing.
- Number of facilitator interventions.
- Offline completion rate.
- Repeat listing creation per artisan.

Commerce:

- Exports completed by channel.
- Buyer inquiries/orders.
- Fulfillment delay rate for ready stock vs made-to-order.
- Return/dispute reasons.

## 4. Build Strategy for DRISHTI

### Phase 1: Judge-ready prototype

Build a vertical slice for 2-3 product categories: textile/dupatta, pottery/decor, basket/handmade utility item. The prototype should include:

- PWA product capture with photo/audio upload.
- Background removal and product image exports.
- ASR or mocked-ASR fallback if local language model setup is too heavy, but keep a real IndicTrans2/LLM pipeline for text.
- Structured listing generator with Pydantic validation.
- pgvector craft/product search.
- Pricing range with transparent formula + comparable retrieval.
- Channel export payloads.
- Admin review dashboard.

### Phase 2: Serious post-screening build

Move from prototype to system:

- Build a craft knowledge base from official GI, ODOP, PM Vishwakarma, handloom/handicraft, and platform schema documents.
- Collect 200-500 local sample product captures with consent.
- Build evaluation datasets for ASR, image quality, listing quality, and pricing.
- Add facilitator mobile flow and role-based review.
- Add ONDC sandbox exploration only after confirming participant/sandbox access requirements.
- Add privacy and consent flows for community/category data.

### Phase 3: Pilot design

Pilot with one cluster or NGO/state-board context, not random individual sellers. A cluster approach solves verification, training, and buyer aggregation. The strongest pitch is "AI-assisted cluster catalog digitization and market-linkage layer for MoSJE beneficiaries", not "consumer marketplace app".

## 5. Risks, Unknowns, and Confidence Flags

- High confidence: SIH26090 exists on the official SIH 2026 problem statement page, and the modal includes the fields summarized above. The official Dataset Link field was blank when fetched.
- High confidence: MoSJE's relevant beneficiary universe includes SC, OBC, Safai Karamchari/Safai Mitra, Divyangjan, DNT/NT/SNT, women SHGs, and other disadvantaged groups, based on PIB Shilp Samagam coverage.
- High confidence: ONDC, GeM, PM Vishwakarma, Indiahandmade, eSARAS, Amazon Karigar, and Flipkart Samarth already address parts of market access, onboarding, cataloging, or training. Therefore, a winning solution must be an integration and intelligence layer, not a duplicate marketplace.
- Medium confidence: TULIP's public technical/API details are sparse. It is clearly a MoSJE e-marketing initiative from PIB, but I did not find enough public documentation to design a direct integration.
- Medium confidence: ONDC direct integration in a hackathon may require registry/sandbox access and compliance steps. Safer demo target is schema-compatible export plus adapter architecture.
- Medium confidence: Real dynamic pricing is only as good as data access. Public datasets help pretrain/evaluate, but current Indian handmade comparables may require partner data, legal scraping, or manual facilitator inputs.
- Medium confidence: Some state boards/NGO platforms expose limited public integration surfaces. The export-pack approach is more robust than assuming APIs.
- Important product risk: Automated pricing can push artisans toward underpricing if optimized for conversion only. The algorithm must protect margin floors and explain tradeoffs.
- Important product risk: AI-generated craft claims can create legal/trust problems. GI, ODOP, material, community, and handmade claims should be evidence-backed or facilitator-approved.

## 6. Source Index

- Official SIH page: https://sih.gov.in/sih2026PS
- Amity mirror used only as corroboration: https://amityhackathon.vercel.app/problems
- MoSJE Shilp Samagam 2026: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2233191&lang=3&reg=3
- MoSJE Shilp Samagam Bengaluru 2025: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2164300
- MoSJE TULIP launch: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2070951
- PM Vishwakarma official: https://pmvishwakarma.gov.in/
- PM Vishwakarma features, PIB: https://www.pib.gov.in/PressReleasePage.aspx?PRID=1959098
- PM Vishwakarma 2026, PIB: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2291931
- Handloom census statistic via PIB: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2148300&lang=2&reg=48
- IBEF handicrafts industry: https://www.ibef.org/exports/handicrafts-industry-india
- GeM artisans/weavers onboarding: https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=1756422
- SARAS Collection on GeM: https://www.pib.gov.in/PressReleasePage.aspx?PRID=1620881
- ONDC official: https://ondc.org/
- ONDC roles: https://www.ondc.org/roles-you-can-play/
- ONDC TEAM scheme, PIB: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2204664
- ONDC TEAM scheme, ONDC: https://www.ondc.org/msme-team-scheme/
- ONDC protocol specs: https://github.com/ONDC-Official/ONDC-Protocol-Specs
- ONDC developer resources: https://resources.ondc.org/tech-resources
- Amazon Karigar seller page: https://sell.amazon.in/grow-your-business/amazon-karigar
- Amazon Karigar critique, Rest of World: https://restofworld.org/2024/amazon-karigar-india-handicraft-makers/
- Flipkart Samarth: https://stories.flipkart.com/flipkart-samarth-artisans-weavers-small-businesses
- MoRD-Flipkart Samarth MoU: https://www.pib.gov.in/PressReleasePage.aspx?PRID=1776789
- Indiahandmade, PIB: https://www.pib.gov.in/FactsheetDetails.aspx?ModuleId=16&NoteId=150719&id=150719&lang=1&reg=35
- eSARAS, PIB: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2279692&lang=1&reg=3
- Digital India eSARAS: https://www.digitalindia.gov.in/initiative/saras-aajeevika-esaras/
- llama.cpp: https://github.com/ggml-org/llama.cpp
- pgvector: https://github.com/pgvector/pgvector
- rembg: https://github.com/danielgatis/rembg
- BRIA RMBG-2.0: https://huggingface.co/briaai/RMBG-2.0
- SAM 2: https://github.com/facebookresearch/sam2
- Qwen2.5-VL: https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct
- Florence-2: https://huggingface.co/microsoft/Florence-2-large
- AI4Bharat IndicConformer: https://github.com/AI4Bharat/IndicConformerASR
- AI4Bharat IndicTrans2: https://github.com/AI4Bharat/IndicTrans2
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- Tesseract: https://github.com/tesseract-ocr/tesseract
- Surya OCR: https://github.com/datalab-to/surya
- BGE-M3: https://huggingface.co/BAAI/bge-m3
- Qwen3-Embedding: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B
- Amazon Berkeley Objects: https://registry.opendata.aws/amazon-berkeley-objects/
- Amazon Reviews 2023: https://amazon-reviews-2023.github.io/
- Stanford Online Products: https://cvgl.stanford.edu/projects/lifted_struct/
- DeepFashion: https://mmlab.ie.cuhk.edu.hk/projects/DeepFashion.html
- DeepFashion2: https://github.com/switchablenorms/deepfashion2
