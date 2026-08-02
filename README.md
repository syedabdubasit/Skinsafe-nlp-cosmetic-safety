# SkinSafe — NLP-Based Cosmetic Ingredient Safety Analyzer

An end-to-end **Natural Language Processing (NLP)** pipeline that automatically analyzes cosmetic product ingredient lists, detects potentially harmful chemicals, verifies marketing claims, and assigns a personalized safety risk score.

Built with **Python** • **Hugging Face Transformers** • **BioBERT** • **DistilBERT** • **DeBERTa** • **NetworkX**

---

# Overview

Understanding cosmetic ingredient labels can be difficult for consumers due to complex chemical names and misleading marketing claims.

**SkinSafe** addresses this problem by automatically:

- Extracting and cleaning ingredient lists
- Identifying harmful or restricted chemicals
- Detecting misleading product claims
- Building an ingredient knowledge graph
- Computing a personalized safety risk score (0–10)

The system combines rule-based methods with transformer-based NLP models and regulatory databases to provide an explainable cosmetic safety analysis.

---

# Features

- Automatic cosmetic ingredient extraction
- Harmful ingredient detection using multi-stage NER
- Marketing claim verification
- Knowledge graph construction
- Personalized GHS-based risk scoring
- Regulatory database integration
- Explainable safety reports

---

# System Architecture

The pipeline consists of six sequential stages:

## 1. Data Cleaning & Filtering

A custom **INCI heuristic filter**, built using the **EU CosIng vocabulary**, separates actual ingredient lists from marketing descriptions and noisy text.

---

## 2. Three-Stage Named Entity Recognition (NER)

Ingredient recognition is performed using a layered architecture:

| Model | Purpose |
|--------|---------|
| **Dictionary Matcher** | Exact matching against CosIng ingredients |
| **BioBERT** | Detects chemically similar ingredients not explicitly listed |
| **Custom DistilBERT** | Learns INCI-specific ingredient recognition using distant supervision |

This combination improves both precision and recall for cosmetic ingredient extraction.

---

## 3. Contradiction Detection

Marketing claims are verified using:

- 16+ handcrafted rule-based checks
- DeBERTa Natural Language Inference (NLI)

Example claims include:

- Fragrance-Free
- Hypoallergenic
- Paraben-Free
- Sulfate-Free
- Alcohol-Free

The system determines whether each claim is:

- Supported
- Contradicted
- Uncertain

---

## 4. Knowledge Graph Construction

A **NetworkX** knowledge graph connects:

- Products
- Ingredients
- Health effects
- Regulatory agencies
- Marketing claims

### Edge Types

- CONTAINS
- CAUSES
- BANNED_IN
- RESTRICTED_IN
- CONTRADICTS
- SUPPORTS

This graph enables explainable reasoning and relationship exploration.

---

## 5. GHS Risk Scoring

Each product receives a **0–10 safety score** based on:

- UN GHS Hazard Codes
- EU CosIng Annex II
- EU CosIng Annex III
- EU CosIng Annex V

Higher scores indicate greater potential health risk.

---

## 6. Report Generation

The final report summarizes:

- Detected ingredients
- Harmful chemicals
- Violated marketing claims
- Risk level
- Personalized safety score

---

# Data Sources

| Source | Description |
|---------|-------------|
| **EU CosIng** | 1,354 banned, 307 restricted, and 61 preservative ingredients |
| **California Safe Cosmetics Program** | 114,635 records covering 54,079 flagged chemicals |
| **Open Beauty Facts** | 11,650 cosmetic products after quality filtering |
| **Jenpharm.com** | 8 Pakistani cosmetic products scraped for local evaluation |

---

# Results

The pipeline was evaluated on **1,831 cosmetic products**.

| Metric | Result |
|---------|-------:|
| Products Analyzed | 1,831 |
| False Marketing Claims Detected | 743 |
| Fragrance-Free Violations | 341 |
| Hypoallergenic Violations | 198 |
| Paraben-Free Violations | 97 |
| Products Rated High / Very High Risk | 17% |
| Knowledge Graph Nodes | 61,204 |
| Knowledge Graph Edges | 89,317 |

---

# Risk Levels

| Score | Risk |
|-------:|------|
| 0–2 | Very Low |
| 2–4 | Low |
| 4–6 | Moderate |
| 6–8 | High |
| 8–10 | Very High |

---
Install dependencies:

```bash
pip install pandas numpy scikit-learn
pip install transformers datasets
pip install torch torchvision
pip install networkx
pip install beautifulsoup4 requests
```

---

# Usage

Run the notebooks in the following order:

```
1. Data_Preprocessing.ipynb
          ↓
2. Ingredient_Extraction.ipynb
          ↓
3. NER_Training.ipynb
          ↓
4. Claim_Verification.ipynb
          ↓
5. Knowledge_Graph.ipynb
          ↓
6. Risk_Scoring.ipynb
```

Google Colab with GPU runtime is recommended for model training.

---

# Project Structure

```
SkinSafe/
│
├── notebooks/
│   ├── Data_Preprocessing.ipynb
│   ├── Ingredient_Extraction.ipynb
│   ├── Claim_Verification.ipynb
│   ├── Knowledge_Graph.ipynb
│   └── Risk_Scoring.ipynb
│
├── datasets/
├── models/
├── outputs/
├── utils/
├── README.md
└── requirements.txt
```

*(Modify the directory structure to match your repository.)*

---

# Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- BioBERT
- DistilBERT
- DeBERTa
- NetworkX
- scikit-learn
- pandas
- BeautifulSoup
- Google Colab

---

# Limitations

- Rule-based contradiction detection may not capture every nuanced marketing claim.
- Product analysis depends on the completeness and accuracy of publicly available ingredient lists.
- The custom DistilBERT model was trained using distant supervision rather than manually annotated cosmetic datasets.
- Risk scores are based on regulatory hazard information and should not replace professional dermatological or medical advice.

---

# Future Work

Potential improvements include:

- Fine-tuning larger biomedical language models
- OCR support for ingredient labels from product images
- Multi-language ingredient recognition
- Personalized recommendations based on skin type and allergies
- Web and mobile application deployment
- Real-time barcode scanning integration

---

# References

- EU CosIng Database
- California Safe Cosmetics Program
- Open Beauty Facts
- Hugging Face Transformers
- BioBERT
- DeBERTa
- DistilBERT

---

ources that made this project possible.
