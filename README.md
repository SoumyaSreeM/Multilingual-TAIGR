# Multilingual-TAIGR

### Multilingual and Multidomain Trust-Aware Argumentation Graphs for Influencer Content Analysis

An extension of TAIGR that explores multilingual influencer content analysis through large language models (LLMs), pragmatic inference, argumentation graphs, multidomain evidence retrieval, semantic verification, and graph-based trust inference.

## 1. Project Overview

Social media influencers frequently communicate factual claims, opinions, recommendations, and persuasive messages through short-form videos. Understanding and evaluating these statements requires more than extracting text: it requires identifying claims, understanding their relationships, retrieving relevant evidence, and estimating how well the claims are grounded.

**Multilingual-TAIGR** explores an integrated pipeline for analyzing influencer content across multiple languages and domains.

The project processes ten input videos in English, Telugu, and Hindi and investigates how multilingual processing, pragmatic analysis, evidence retrieval, and trust inference can be combined in an argumentation graph framework.

## 2. Research Objectives

- Process multilingual influencer video content.
- Extract meaningful takeaways and standalone statements.
- Identify factual claims and rhetorical characteristics.
- Construct argumentation graphs representing claim relationships.
- Determine which claims are suitable for fact-checking.
- Retrieve supporting and opposing evidence from multiple sources.
- Evaluate evidence relevance and stance.
- Apply graph-based inference to estimate claim grounding.
- Investigate evidence-grounded verification of extracted takeaways.

## 3. System Architecture

The implementation is organized into three primary stages, followed by an additional takeaway verification and audit workflow.

```text
Input Influencer Videos
          |
          v
+-----------------------------+
| Stage 1: Multilingual       |
| Processing                 |
|                             |
| Transcription               |
| Language Processing         |
| Translation                 |
| Takeaway Extraction         |
+-----------------------------+
          |
          v
+-----------------------------+
| Stage 2: Pragmatic          |
| Inference                  |
|                             |
| Statement Preprocessing     |
| Rhetorical Classification   |
| Claim Identification        |
| Relationship Extraction     |
| Argumentation Graphs        |
+-----------------------------+
          |
          v
+-----------------------------+
| Stage 3: Evidence and       |
| Trust Inference            |
|                             |
| Checkworthiness             |
| Query Expansion             |
| Evidence Retrieval          |
| Evidence Reranking          |
| Stance Classification       |
| Max-Sum Inference           |
+-----------------------------+
          |
          v
+-----------------------------+
| Takeaway Verification      |
|                             |
| Transcript Fidelity         |
| Aspect Extraction           |
| Evidence Verification       |
| NLI and Reliability Audits  |
+-----------------------------+
          |
          v
     Final Results
```

## 4. Methodology

### Stage 1 — Multilingual Processing

The first stage prepares influencer video content for downstream analysis.

Key operations:

- Audio preprocessing using FFmpeg.
- Speech transcription using Whisper and Indic transcription models.
- Multilingual translation experiments using NLLB and IndicTrans2.
- English transcript preparation.
- Takeaway extraction using Qwen2.5-1.5B-Instruct.

The input collection contains ten videos:
- English: 4 videos
- Telugu: 3 videos
- Hindi: 3 videos


### Stage 2 — Pragmatic Inference

This stage analyzes the meaning and structure of statements extracted from the transcripts.

Key operations:

- Standalone statement preprocessing.
- Rhetorical characteristic classification.
- Explicit and implicit statement analysis.
- Factual claim identification.
- Claim-to-takeaway relationship extraction.
- Argumentation graph construction using NetworkX.

Qwen2.5-7B-Instruct is used for major language-model-based inference tasks.

Experimental graph construction produced:
- 10 extracted takeaways.
- 60 identified claims.
- 70 graph nodes.
- 48 graph edges, including direct and weak relationships.

### Stage 3 — Evidence and Trust Inference

This stage investigates whether identified claims can be grounded in external evidence.

Key operations:

1. Claim checkworthiness classification.
2. Supporting and opposing query generation.
3. Multidomain evidence retrieval.
4. Evidence relevance reranking.
5. Evidence stance classification.
6. Evidence-augmented argumentation graph construction.
7. Factor-graph-based trust inference using exact Max-Sum message passing on forests.

Evidence retrieval uses sources and services including:
- OpenAlex
- PubMed
- General web search

The cross-encoder model, cross-encoder/ms-marco-MiniLM-L-6-v2, is used for evidence passage reranking.

Qwen2.5-7B-Instruct is used for claim analysis and evidence stance classification.

Experimental outputs included:
- 60 candidate claims.
- 52 claims classified as checkworthy after refinement.
- 520 generated search queries.
- 734 claim-document pairs.
- 2,236 passages processed during reranking.
- 152 selected evidence passages.
- 30 accepted evidence items after validation.
- An evidence-augmented graph containing 100 nodes and 78 edges.

The claim-level experimental verdict distribution was:

| Verdict | Number of claims |
|---|---:|
| Evidence Supported | 15 |
| Structural Inference Only | 24 |
| Insufficient Evidence | 13 |
| Not Assessed | 8 |

The trust inference component produced grounded and ungrounded claim classifications under the selected experimental factor-graph potentials.

These scores are experimental outputs and should not be interpreted as calibrated probabilities of factual correctness.

### Additional Workflow — Takeaway Verification

An additional verification workflow investigates whether extracted takeaways faithfully represent their original transcripts and whether available evidence supports their content.

Key operations:

- Transcript-to-takeaway fidelity checking.
- Verifiable aspect extraction.
- Aspect-level evidence retrieval and reranking.
- Semantic evidence verification.
- Natural Language Inference (NLI) analysis.
- Evidence reliability and citation-scope audits.
- Trust-aware decision experiments.

The automated aspect-level verification produced:
- 8 takeaways classified as Correct.
- 2 takeaways classified as Unverifiable.

These are preliminary automated classifications, not independently validated ground-truth labels. An alternative strict trust-aware decision policy also produced more conservative results.

## 5. Technologies and Models

| Component | Technology / Model |
|---|---|
| Programming language | Python |
| Development environment | Google Colab |
| Deep learning framework | PyTorch |
| Audio processing | FFmpeg |
| Speech recognition | Whisper and Indic transcription models |
| Translation | NLLB and IndicTrans2 |
| Language understanding | Qwen2.5-1.5B-Instruct |
| Claim and pragmatic analysis | Qwen2.5-7B-Instruct |
| Evidence reranking | MS MARCO MiniLM Cross-Encoder |
| Graph construction | NetworkX |
| Trust inference | Factor Graphs and Max-Sum |
| Academic evidence retrieval | OpenAlex and PubMed |
| Semantic verification | NLI-based analysis |

## 6. Repository Structure

```text
Multilingual-TAIGR/
│
├── README.md
├── .gitignore
│
├── MULTILINGUAL_TAIGR_IMPLEMENTATION.ipynb
├── Multilingual_TAIGR__Project_Report.pdf
│
├── data/
│   └── video_sources.csv
│
└── results/
    ├── consolidated_taigr_results.csv
    ├── FINAL_SUBMISSION_SUMMARY.json
    ├── FINAL_TAKEAWAY_VERIFICATION_TABLE.csv
    ├── evidence_reliability_audit.csv
    └── trust_aware_takeaway_results.csv
```

The implementation notebook contains the experimental workflow. The CSV file records the original input video URLs.

## 7. Experimental Limitations

The results should be interpreted in the context of the following limitations:

- The input collection is limited to ten videos.
- Evidence retrieval coverage varies across claims and domains.
- Retrieved evidence does not necessarily establish the complete scope of a claim.
- Automated model judgments may contain semantic and reasoning errors.
- Takeaway correctness classifications have not been independently validated against a human-annotated ground-truth dataset.
- No independently established precision, recall, F1-score, or factual accuracy metric is claimed.
- Factor-graph trust scores depend on the selected experimental potentials and are not calibrated probabilities.


## 8. Research and Reproducibility

The main implementation is provided as a Jupyter notebook:

`MULTILINGUAL_TAIGR_IMPLEMENTATION.ipynb`

The project was developed using Google Colab and GPU-accelerated model inference.

Reproducing the full pipeline may require downloading pretrained models, configuring API access, installing dependencies, and preparing the original input data.

Model weights and large pretrained checkpoints are not included in this repository.

## 9. Project Status

**Research prototype — experimental implementation.**

This repository documents an experimental extension of TAIGR for multilingual influencer content analysis, evidence grounding, and trust inference.

---

**Author:** Soumya Sree M 

**Repository:** [Multilingual-TAIGR](https://github.com/SoumyaSreeM/Multilingual-TAIGR)
