# Round 5 Verification Research - Consumer-Facing SIH 2026 Candidates

Date: 2026-08-22  
Scope: same-day verification research using live web search plus downloaded SIH problem-statement archives where available. I treated the old `sih2025PS` route as only partially verifiable because the live official page returns 403; the 2025 source below is an archived PDF scrape of that page, not a first-party live official page.

## Source Set Checked

- SIH 2026 official problem bank: https://sih.gov.in/sih2026PS
- SIH 2023 archived problem-statement PDF from ABESIT notice: https://www.abesit.in/wp-content/uploads/2023/09/SIH2023-Notice-2.pdf
- SIH 2024 official downloadable XLSX: https://www.sih.gov.in/letters/SIH_PS_2024.xlsx
- SIH 2025 archived PDF scrape of `https://www.sih.gov.in/sih2025PS`: https://www.driems.ac.in/wp-content/uploads/2025/09/Smart-India-Hackathon_PROBLEM-STATEMENTS.pdf
- Market/product/paper/GitHub sources cited inline below.

## 1. SIH26104 - AI-Powered Real-Time Detection and Prevention of Voice Cloning Impersonation Attacks

Official 2026 scope: SIH26104 asks for near-real-time analysis of incoming voice streams, synthetic/cloned-voice risk scoring, alerting before sensitive actions, privacy-preserving inference, APIs/SDKs, and support for Indian languages/accents. Source: https://sih.gov.in/sih2026PS

### a. Past SIH overlap

No exact prior SIH match found in 2023, 2024, or the archived 2025 list.

- 2023: I searched the archived PDF for `voice`, `cloning`, `impersonation`, `deepfake`, and related terms. The only loose “impersonation” adjacency I found was SIH1364, “Fake Social Media Profile detection and reporting,” which is online-profile fraud, not voice-cloning call detection. Source: https://www.abesit.in/wp-content/uploads/2023/09/SIH2023-Notice-2.pdf
- 2024: the official XLSX had voice-adjacent items such as real-time voice-to-text/text-to-voice accessibility and voice-controlled learning games, but no `cloning`, `deepfake`, or voice impersonation prevention match. Source: https://www.sih.gov.in/letters/SIH_PS_2024.xlsx
- 2025: the archived 101-statement PDF did not show a voice-cloning/deepfake call-detection problem. Source: https://www.driems.ac.in/wp-content/uploads/2025/09/Smart-India-Hackathon_PROBLEM-STATEMENTS.pdf

### b. Existing solutions / saturation

High saturation at the model/product layer.

- Open-source: AASIST is an official PyTorch implementation for audio anti-spoofing; its README ties it to ASVspoof datasets and anti-spoofing baselines. Source: https://github.com/clovaai/aasist
- Dataset/benchmark: ASVspoof 2021 released logical-access, physical-access, and deepfake databases with bonafide and spoofed speech. Source: https://www.asvspoof.org/index2021.html
- Commercial/consumer-facing: Google announced Android fake-call detection for impersonation scams using AI deepfakes. Source: https://blog.google/security/android-fake-call-detection/
- Commercial/enterprise: Hiya, Pindrop, Reality Defender, and Resemble AI all advertise real-time or near-real-time audio/voice deepfake detection products. Sources: https://www.hiya.com/products/protect/ai-voice-detection, https://www.pindrop.com/, https://www.realitydefender.com/, https://www.resemble.ai/products/detect
- Important caveat: a Podonos benchmark says common open-source detectors trained on ASVspoof 2019 LA scored only 48-63% on its dataset, barely above random. Source: https://www.podonos.com/blog/deepfake-audio-benchmark

### c. Feasibility red flags for one-week pitch deck

- The deck is feasible; a credible live product claim is not. Real-time in-call detection across telephony/VoIP/audio compression, Indian languages, background noise, and voice conversion attacks is research-hard.
- Without a strong evaluation story, this risks sounding like “wrap AASIST/RawNet2 and show a score.” Judges may ask why the model works on Indian accents, WhatsApp audio, noisy calls, and unseen TTS/voice-conversion systems.
- Privacy/on-device claims are attractive but hard to substantiate without latency and memory benchmarks.
- Strong pitch angle: position it as a citizen-first suspicious-call triage tool, not a carrier-grade detection system. Demonstrate risk scoring, safe-action recommendations, and fallback verification flow. Be explicit that model accuracy will be benchmarked against curated multilingual/noisy test sets.

### d. Verdict

RISKY - topical and compelling, but competition saturation and detector generalization risk are high.

## 2. SIH26090 - AI-Driven Market Linkage and Smart Cataloging Mobile Application for Marginalized Artisans

Official 2026 scope: SIH26090 asks for AI product photo enhancement, multilingual auto-cataloging from regional-language voice notes, SEO-ready descriptions in English/Hindi, dynamic pricing assistance, and buyer/government-marketplace linkage for marginalized artisans. Source: https://sih.gov.in/sih2026PS

### a. Past SIH overlap

Close prior SIH overlap exists, but not exact.

- 2023: SIH1355 was “Developing solutions to effective market linkage and promotion of One District One Product.” This is close in market-linkage intent but lacks AI cataloging, image enhancement, voice input, and marginalized-artisan onboarding. Source: https://www.abesit.in/wp-content/uploads/2023/09/SIH2023-Notice-2.pdf
- 2023: SIH1413 “Dak Ghar Niryat Kendra” targeted small exporters/artisans/MSMEs who lack web portals and find e-commerce compliance expensive; this is close to artisan/MSME e-commerce enablement. Source: https://www.abesit.in/wp-content/uploads/2023/09/SIH2023-Notice-2.pdf
- 2024: SIH1757 “India Post A Bridge for Indian Diaspora...” sought to connect diaspora buyers with local sellers/MSMEs/artisans for traditional/ethnic/handicraft products. Close market-linkage overlap, but not AI smart cataloging. Source: https://www.sih.gov.in/letters/SIH_PS_2024.xlsx
- 2025: I did not find an artisan/cataloging match in the archived 2025 PDF; the closest e-commerce item was a legal-metrology compliance checker for e-commerce platforms, which is not this problem. Source: https://www.driems.ac.in/wp-content/uploads/2025/09/Smart-India-Hackathon_PROBLEM-STATEMENTS.pdf

### b. Existing solutions / saturation

Moderate saturation in component tools; lower saturation in the combined beneficiary-specific workflow.

- Generic AI listing generation is already commoditized: Listagrow generates SEO-ready listings from product photos. Source: https://listagrow.com/free-ai-product-description-generator
- Catalog-scale e-commerce content automation exists: Describely advertises catalog enrichment, brand rules, bulk generation, and publishing workflows. Source: https://describely.ai/blog/best-ai-product-description-generator-in-2026-compared-for-ecommerce-teams
- Open-source product-photo tooling exists: GitHub’s `ai-product-photography` topic includes open-source product photography studios and e-commerce image workflow projects. Source: https://github.com/topics/ai-product-photography
- Open-source artisan marketplace examples exist: Kalakriti is a MERN e-commerce platform for artisans/craftspeople. Source: https://github.com/shopkalakriti/shopkalakriti.live
- Published artisan e-commerce work exists: EPICRAFT is a MERN e-commerce platform for Indian handicraft/handloom artisans. Source: https://www.researchgate.net/publication/370482840_EPICRAFT-_Ecommerce_for_Artisans
- Real problem validation is strong: IDR reports that low digital selling training, device access, language barriers, high commissions, and platform dominance keep Indian artisans out of e-commerce. Source: https://idronline.org/article/ecosystem-development/indian-artisans-are-still-missing-from-e-commerce-platforms/

### c. Feasibility red flags for one-week pitch deck

- The pitch deck is very feasible because the workflow can be visually demonstrated with before/after product photos, generated multilingual listings, and a mock marketplace export.
- The weak point is dynamic pricing: true price suggestions need live marketplace data, craft category normalization, raw-material costs, and regional demand. Treat pricing as “price intelligence cues with confidence bands,” not authoritative pricing.
- Market linkage can become a generic marketplace CRUD app. The deck should focus on the hard user moment: a low-literacy artisan turns a phone photo + voice note into a buyer-ready catalog listing.
- Need to avoid overclaiming ONDC/GeM integration unless actual APIs, onboarding constraints, and seller verification flows are researched. Show integration-ready architecture instead.

### d. Verdict

STRONG - some past overlap and many component tools, but the integrated artisan-first workflow is pitchable, empathetic, and buildable.

## 3. SIH26111 - Smart AI-Enabled Rapid Feed and Silage Quality Testing System for Dairy Farmers

Official 2026 scope: SIH26111 asks for rapid cattle-feed/silage testing: nutrition quality, adulteration/contamination, instant advisories, storage/silage monitoring, possible portable devices, smartphone analysis, AI prediction, NIR spectroscopy, computer vision, and offline multilingual farmer UI. Source: https://sih.gov.in/sih2026PS

### a. Past SIH overlap

No exact past SIH match found; several dairy/agri adjacencies exist.

- 2023: SIH1373 was dairy plant energy/hygiene/packaging-waste monitoring, not feed or silage testing. Source: https://www.abesit.in/wp-content/uploads/2023/09/SIH2023-Notice-2.pdf
- 2024: SIH1560 asked for rapid colorimetric/AI methods for microbial quality of raw milk and milk products; this is dairy-quality testing but not cattle feed/silage. Source: https://www.sih.gov.in/letters/SIH_PS_2024.xlsx
- 2024: SIH1673 asked for an AI-based farmer disease diagnostic/reporting portal for livestock and crops; this is livestock/farmer AI but not feed quality testing. Source: https://www.sih.gov.in/letters/SIH_PS_2024.xlsx
- 2025: the archived list included image-based cattle/buffalo breed recognition, animal type classification, farm biosecurity, and MRL/AMU monitoring in livestock, but I found no feed/silage quality testing statement. Source: https://www.driems.ac.in/wp-content/uploads/2025/09/Smart-India-Hackathon_PROBLEM-STATEMENTS.pdf

### b. Existing solutions / saturation

Saturation is high in real-world hardware/spectroscopy products, lower in open-source consumer app demos.

- Commercial NIR feed analysis exists: trinamiX + Eurofins advertise on-farm forage analysis with mobile NIR technology and validated forage models for dairy cow and cattle feed. Source: https://trinamixsensing.com/application/cattle-feed-analysis/
- Research exists for portable NIR forage testing: Rego et al. present a portable IoT NIR spectroscopic system to analyze dairy-farm forage quality. Source: https://www.researchgate.net/publication/342423486_A_portable_IoT_NIR_spectroscopic_system_to_analyze_the_quality_of_dairy_farm_forage
- Research exists for real-time silage image analysis: Rocha et al. developed a real-time image-analysis/ML system for corn silage kernel processing score; their paper reports strong correlation with mechanical sieving. Source: https://www.sciencedirect.com/science/article/abs/pii/S0168169922007232
- Open-source feed optimization exists, but it is nutrition/ration optimization rather than sensor/image-based quality testing. Source: https://github.com/Jebin1999/Feed-optimisation-for-Ruminants-
- Public GitHub dairy-cow CV projects exist, but mostly for cow monitoring/identification/behavior rather than feed/silage adulteration or toxin detection. Source: https://github.com/topics/dairy-cow

### c. Feasibility red flags for one-week pitch deck

- Biggest red flag: a photo alone cannot reliably estimate crude protein, energy, minerals, urea adulteration, aflatoxins/mycotoxins, or pH. Those need lab tests, chemical strips, NIR spectroscopy, biosensors, or calibrated hardware.
- A pitch-deck-only submission can still work if framed as a hybrid workflow: smartphone vision for visible spoilage/mould/particle size/storage issues, optional low-cost strip/NIR attachment for chemical indicators, and advisory logic for next actions.
- Dataset availability is the hard part. Need to say how samples will be collected and labeled: dairy cooperatives, feed labs, extension workers, controlled adulteration tests, and NIR/reference-lab calibration.
- The solo builder can credibly build the app/backend/advisory layer in a week, but not validate feed chemistry. The deck should avoid claiming full nutritional lab replacement.

### d. Verdict

VIABLE WITH CAVEATS - less hackathon-crowded than generic crop disease, but must avoid “photo magically detects toxins/protein” overclaiming.

## Final Ranking for Tonight

1. SIH26090 - STRONG. Best same-day submission fit: clear user pain, strong demo narrative, feasible deck, manageable caveats.
2. SIH26111 - VIABLE WITH CAVEATS. Good niche and less generic, but only if positioned as hybrid rapid triage + advisory, not pure photo chemistry.
3. SIH26104 - RISKY. Excellent urgency, but crowded with strong commercial players and hard real-world evaluation.

## Unverified / Limited Items

- I could not verify the live official 2025 page because `https://sih.gov.in/sih2025PS` returned 403 during this run. I used the DRIEMS archived PDF scrape and search results that point back to the official route.
- I did not install paid APIs or log into GitHub advanced code search; GitHub findings are from public web-visible pages.
- For the 2024 XLSX, I downloaded and parsed the official SIH file locally; citations point to the official downloadable XLSX because it is not rendered as line-addressable HTML.
