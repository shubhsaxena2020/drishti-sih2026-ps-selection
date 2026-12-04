# Round 6: Simplest Genuine-AI SIH 2026 Picks

Filter used: `Category = Software`; ignored uniqueness/competition completely; ranked only by solo-developer build simplicity.

| Rank | PS Number | Title | One Single AI Task | Trivially Scoped Build |
|---:|---|---|---|---|
| 1 | SIH26031 | Quality assessment and grading of onions are often subjective and vary across procurement centers, resulting in disputes and inconsistencies. | Image classification of one onion photo into grade/quality class. | Build a React upload page where the user submits one onion image and a FastAPI model returns `Grade A/B/C` with confidence. |
| 2 | SIH26131 | Early detection and management of crop diseases and pest infestations | Image classification of one crop/leaf photo into disease or pest label. | Build a single image-upload app that predicts the crop disease/pest class and shows one short recommendation. |
| 3 | SIH26165 | AI/NLP Engine to Detect Serious Injury & Fatality (SIF) Precursors in OIL's Unsafe-Act/Unsafe-Condition and Near-Miss Reports | Text classification of one safety report into `SIF precursor` vs `not SIF precursor`. | Build a textarea-based web app where a user pastes one near-miss report and the model returns a risk label plus confidence. |
| 4 | SIH26092 | AI-Driven Scheme Matching for Marginalized Entrepreneurs | Simple profile-to-scheme recommendation/matching. | Build a form for one entrepreneur profile and return the top 3 matching schemes using a lightweight similarity model. |
| 5 | SIH26108 | AI-Powered Recommendation Engine for Identifying Applicable Indian Standards for Procurement Specifications | Text matching from one procurement specification to relevant standards. | Build a one-box text input where the user pastes a procurement description and the app returns the closest matching BIS/Indian standards from a small local corpus. |
| 6 | SIH26034 | Software System to check compliance of Packaged Commodities under Legal Metrology(Packaged Commodities) Rules, 2011 by scanning products, images and labels. | OCR extraction from one product-label image. | Build an upload page that extracts label fields from one package image and runs a few deterministic checks for missing fields. |
| 7 | SIH26018 | Intelligent Land Record Digitization and Validation System | OCR/key-field extraction from one scanned land-record document. | Build a document-upload app that extracts owner name, survey number, area, and date from one scanned record and highlights missing fields. |
| 8 | SIH26038 | Explainable AI for Diabetic Retinopathy Screening in Rural India | Retinal image classification into DR severity. | Build a single retinal-image upload flow that returns a DR severity class and a basic Grad-CAM heatmap. |

