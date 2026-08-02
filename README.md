# SkinSafe — NLP-Based Cosmetic Ingredient Safety Analyzer

An end-to-end NLP pipeline that automatically reads cosmetic product ingredient lists, identifies harmful chemicals, detects false marketing claims, and assigns a personalized risk score from 0 to 10.

---

## Overview

Most people can't decode the long ingredient lists on cosmetic products, and many products make claims like *fragrance-free* or *hypoallergenic* that aren't always accurate. SkinSafe automates this check using a six-stage NLP pipeline backed by EU and UN regulatory databases.

---

## How It Works

The pipeline runs six stages in sequence:

1. **Data Cleaning & Filtering** — A custom INCI heuristic filter (built from CosIng vocabulary) separates real ingredient lists from marketing text.

2. **Three-Stage NER** — Harmful ingredients are identified through a layered approach: a dictionary matcher against CosIng, BioBERT for chemically similar unlisted ingredients, and a custom DistilBERT trained via distant supervision on INCI-specific text.

3. **Contradiction Detection** — 16+ rule-based checks combined with a DeBERTa NLI model verify whether marketing claims are supported or contradicted by the actual ingredient list.

4. **Knowledge Graph** — A NetworkX graph connects products, ingredients, health effects, and regulatory sources with typed edges (CONTAINS, CAUSES, BANNED IN, CONTRADICTS, etc.).

5. **GHS Risk Scoring** — Each product receives a risk score (0–10) calibrated against UN GHS hazard codes from EU CosIng Annex II, III, and V.


---

## Data Sources

| Source | Details |
|---|---|
| EU CosIng | 1,354 banned, 307 restricted, 61 preservative ingredients |
| California Safe Cosmetics Program | 114,635 rows covering 54,079 flagged chemicals |
| Open Beauty Facts | 11,650 products after quality filtering |
| Jenpharm.com | 8 Pakistani cosmetic products scraped for local testing |

---

## Results

Across 1,831 products analyzed:
- 743 false marketing claims detected
- Most violated: *fragrance-free* (341), *hypoallergenic* (198), *paraben-free* (97)
- 17% of products rated HIGH or VERY HIGH risk
- Knowledge graph: 61,204 nodes, 89,317 edges

---

## Tech Stack

`Python` · `BioBERT` · `DistilBERT` · `DeBERTa` · `NetworkX` · `HuggingFace Transformers` · `scikit-learn` · `pandas` · `Google Colab`
