# André Ramos

**Artificial Intelligence and Data Science undergraduate at Universidade da Beira Interior (UBI), Portugal**

I build and evaluate AI and machine learning systems through independent projects and collaborative technical challenges, with an emphasis on reproducible experiments and reliable software.

*Build it, then prove it.*

## Featured Research

### MissingLink — Cue Sensitivity in Linear Probes

Can a linear probe become sensitive to an irrelevant wording cue while still tracking whether a set of facts determines an item's price?

[Research repository](https://github.com/andrejr03/missinglink-research) · [Manuscript (PDF)](https://github.com/andrejr03/missinglink-research/blob/3ac99d332417ade7f0ba566aae5629c258dbfea5/docs/research/MISSINGLINK_RESEARCH_MANUSCRIPT_v1.1.pdf) · [Research Explorer (local app)](https://github.com/andrejr03/missinglink-research/tree/3ac99d332417ade7f0ba566aae5629c258dbfea5/explorer) · [YouTube presentation](https://youtu.be/SD1DQu4Bn-Y)

<a href="https://github.com/andrejr03/missinglink-research"><img src="assets/missinglink-explorer-overview.png" alt="MissingLink Research Explorer overview, showing how sensitivity to the wording cue rose while target discrimination stayed close to baseline at 75% agreement and fell near chance at 100%" width="760" /></a>

**Method.** The study trained linear probes on Qwen2.5-1.5B-Instruct activations using synthetic price problems with exact labels. It varied how often a label-preserving wording edit agreed with the label in training, then measured cue sensitivity and target ranking separately.

**Findings.** At 75% cue–label agreement, the edit strongly influenced rankings while target discrimination with wording held fixed stayed close to balanced training (0.679 vs. 0.698). At 100% agreement, it fell to 0.513 (chance is 0.5). A text-only control reproduced the cue effect, and transfer to two harder problem families was near chance. In a separate study, both model evaluators classified all 256 sampled prompts correctly under their respective presentation conditions. Exact checks found one invalid proof and one citation of an unstated fact.

I authored this exploratory, non-peer-reviewed study with substantial AI assistance. The probing results cover one small model in one synthetic domain and do not establish which information the model uses causally.

## Academic Achievements & Awards

- **University admission grade:** 19.2/20
- **2nd Place** — CTRL+F, Aveiro Tech City Hackathon 2026 (team award)
- **National Winner** — MILAGE Aprender+ 2026, Mathematics A
- **11th Place** — Portuguese National AI Olympiad (ONIA), 2026

## Research & Technical Interests

- **Research:** LLM interpretability and representation analysis · Machine learning and deep learning · Experimental methodology and reproducibility · AI evaluation and reliability
- **Engineering:** AI and ML systems engineering · LLMOps and runtime verification · Backend and platform engineering · Computer vision and recommendation systems

## Collaborative Projects & Hackathons

### CTRL+F — AI-Powered Urban Asset Mapping

**2nd Place — Aveiro Tech City Hackathon 2026**

<img src="assets/CTRLF_URBAN_ASSET_MAPPING_SHOWCASE.jpg" alt="CTRL+F interface showing urban assets on a map of Aveiro and a pedestrian crossing sign in the review panel" width="520" />

**Team:** Overfit Happens (three students)

CTRL+F uses street-level imagery to detect, classify and geolocate urban assets such as signs, waste containers, street lighting and benches. The pipeline merges detections across views into a GeoJSON inventory. A map interface allows technicians to review and validate the mapped assets.

**Focus:** Computer Vision · Geospatial Data · Multi-view Deduplication · Human Validation

**Repository:** [github.com/AndrePutoi/Overfit-Happens_CTRL-F](https://github.com/AndrePutoi/Overfit-Happens_CTRL-F)

## Selected AI Projects

### Kalibra — Reproducible Visual-Inspection Runtime

<a href="https://andrejr03.github.io/kalibra/"><img src="assets/kalibra-runtime-inspection.png" alt="Kalibra governed runtime inspection with PCB input, PaDiM anomaly overlay, raw map, and recorded localization" width="520" /></a>

A governed, reproducible visual-inspection runtime that verifies a PaDiM anomaly signal survives training, ONNX export, and ONNX Runtime. On the VisA proxy dataset, runtime equivalence across 6,492 samples recorded a maximum absolute deviation of `7.105e-15` against a `1e-12` tolerance—evidence of signal preservation through the integrated runtime, not accuracy, calibration, production readiness, or cross-domain validity.

**Focus:** ML Systems Engineering · Reproducibility · Runtime Verification · ONNX Runtime · Deterministic Replay · Provenance Evidence

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/kalibra](https://github.com/andrejr03/kalibra)

**Live portfolio:** [andrejr03.github.io/kalibra](https://andrejr03.github.io/kalibra/)

### Prisma v2 — Local-First LLMOps Runtime Core

<img src="assets/01_ENGINEERING_OVERVIEW.png" alt="Prisma v2 engineering overview" width="620" />

A local-first LLMOps runtime core focused on deterministic execution, persistence, evaluation, observability, prompt lifecycle, readiness, and operational tooling.

**Focus:** Local-First AI Runtime · LLMOps · Deterministic Execution · Persistence · Evaluation · Observability · Operational Tooling

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/prisma-llmops](https://github.com/andrejr03/prisma-llmops)

### Prisma — Production LLM Engineering Platform

<img src="assets/PRISMA_02_EVALUATION_COMMAND_CENTER.png" alt="Prisma v1 evaluation command center" width="620" />

Prisma v1 is a local-first LLM engineering platform focused on Retrieval-Augmented Generation (RAG), AI evaluation, prompt regression, runtime observability, and source-grounded AI workflows. It demonstrates practical engineering around retrieval quality, evaluation, and reliable LLM application development.

**Focus:** Retrieval-Augmented Generation · AI Evaluation · Prompt Regression · Runtime Observability · Source-Grounded AI

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/prisma](https://github.com/andrejr03/prisma)

### Crosswise — AI Document Reconciliation System

<img src="assets/CROSSWISE_REVIEWER_DISCREPANCY_SHOWCASE.png" alt="Crosswise document reconciliation discrepancy showcase" width="520" />

An AI system that reconciles invoices, purchase orders, and receipts, detects field-level discrepancies, preserves evidence, measures reliability, and routes uncertain cases to human review.

**Focus:** Document Intelligence · Reconciliation Systems · Reliability Scoring · Human Review · Explainable AI

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/crosswise](https://github.com/andrejr03/crosswise)

### LexiBench AI — AI Evaluation & Reliability Workbench

<img src="assets/LEXIBENCH_AI_WORKBENCH_HERO_v1.0.png" alt="LexiBench AI evaluation workbench showcase" width="520" />

An AI evaluation and reliability project for source-grounded question answering over the EU AI Act. LexiBench combines a versioned benchmark, evidence-completeness scoring, retrieval evaluation, failure taxonomy, and a static evaluation workbench to measure how reliably AI systems answer source-grounded questions.

**Focus:** AI Evaluation · Reliability Engineering · Evidence Completeness · Grounded Retrieval · Responsible AI

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/lexibench-ai](https://github.com/andrejr03/lexibench-ai)

### StudentFit Bavaria — AI-Powered Student Housing Recommendation System

<img src="assets/STUDENTFIT_BAVARIA_AI_HOUSING_RECOMMENDATION_SHOWCASE.png" alt="StudentFit Bavaria housing recommendation showcase" width="520" />

A recommendation system that helps students find housing that fits their needs, combining a transparent fit-scoring approach with geospatial analysis. It frames housing search as a decision-intelligence problem — ranking options against personal priorities rather than a single price filter.

**Focus:** Recommendation Systems · Decision Intelligence · Geospatial Analytics · Student Fit Scoring

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/studentfit-bavaria](https://github.com/andrejr03/studentfit-bavaria)

### StatSport — Explainable Football Match Prediction

<img src="assets/STATSPORT_PREDICTION_CENTER_SHOWCASE_2027_v1.0.png" alt="StatSport prediction center showcase" width="520" />

A football match prediction tool that pairs predictive modelling with clear, human-readable explanations for each forecast. The goal is not just to predict outcomes, but to surface *why* the model leans a certain way and how confident it is.

**Focus:** Machine Learning · Football Prediction · Explainable AI · Model Evaluation · Predictive Analytics

**Status:** Completed Portfolio Project

**Repository:** [github.com/andrejr03/statsport](https://github.com/andrejr03/statsport)

## Tools & Technologies

- **Runtime & ML Systems:** Python · ONNX · ONNX Runtime · NumPy
- **Backend & Persistence:** FastAPI · SQLAlchemy 2.0 · Alembic · Pydantic
- **Quality & Delivery:** pytest · mypy · Ruff · Git · GitHub · GitHub Actions

## Current Focus

- Studying Artificial Intelligence and Data Science at UBI
- Pursuing independent work on LLM interpretability and experimental methodology
- Developing reliable AI and machine learning systems and documenting reproducible evaluations across my portfolio

## Contact

- **LinkedIn:** https://www.linkedin.com/in/andr%C3%A9-ramos-8307b5416/
- **YouTube:** [André Ramos](https://www.youtube.com/@andreramos_03)
