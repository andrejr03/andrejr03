# André Ramos

**Artificial Intelligence & Data Science Undergraduate @ UBI | AI Research, LLM Interpretability, AI Evaluation & ML Systems Engineering**

I study Artificial Intelligence and Data Science at the University of Beira Interior (UBI), Portugal. Through independent projects and collaborative technical challenges, I build and evaluate AI and machine learning systems with an emphasis on reproducible experiments and reliable software.

*Build it, then prove it.*

## Academic Achievements

- **University admission grade:** 19.2/20
- **National Winner** — MILAGE Aprender+ 2026, Mathematics A
- **11th Place** — Portuguese National AI Olympiad (ONIA), 2026

## Research & Technical Interests

- **Research:** LLM interpretability and representation analysis · Machine learning and deep learning · Experimental methodology and reproducibility · AI evaluation and reliability
- **Engineering:** AI and ML systems engineering · LLMOps and runtime verification · Backend and platform engineering · Computer vision and recommendation systems

## Ongoing Research

### MissingLink — LLM Interpretability, Linear Probing and Structural Generalisation

An ongoing experimental research project investigating how linear probes respond to matched linguistic interventions and structural changes in arithmetic determinacy tasks.

**Focus:** LLM Interpretability · Representation Analysis · Linear Probing · Structural Generalisation · Experimental Methodology · Reproducibility

**Status:** Ongoing Research Project — experimental validation pending. Engineering implementation and independent software acceptance are complete. Scientific experiments and results remain pending.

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
