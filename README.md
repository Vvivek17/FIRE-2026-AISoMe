# A MuRIL-Based Approach for Climate Change Stance Detection in Hindi and Bengali

**FIRE 2026 · AISoMe Track (Artificial Intelligence on Social Media) · Team NexaNLP · Paper ID 179**

**Authors:** Vivek Gowda, Alam Nawaz Sha, Hemanth B L, G Rekha, Pallavi M S, Atharv Mahesh Yarandole, Asha Hegde  
School of Information Science, Presidency University, Bangalore, India

---

## Repository Contents

- [`NexaNLP_Poster_AISoMe.pdf`](./NexaNLP_Poster_AISoMe.pdf) — Conference poster presented at FIRE 2026 (AISoMe Track, 19 Dec 2026).
- [`fireeeeee1 (1).ipynb`](./fireeeeee1%20(1).ipynb) — Training and inference notebook fine-tuning `google/muril-base-cased` for three-class climate change stance detection (`Favour`, `Against`, `None`).

## Overview

- **Target Claim:** *"Climate change and global warming is a serious concern"*
- **Training Data:** Combined GWSD and SemEval-2016 Task 6 (climate-change subset) mapped to 3 classes, deduplicated (4,839 unique samples), and class-balanced (1,706 per class; 5,118 total) with an 80:20 stratified split.
- **Model & Setup:** `google/muril-base-cased`, max length 128 tokens, batch size 8, learning rate `2e-5`, weight decay `0.01`, 20 epochs, FP16, seed 42.

## Results

| Evaluation | Metric | Score / Distribution |
|---|---|---|
| English Validation (80:20 split) | Macro-F1 | **0.8626** |
| Official Test — Hindi (best of 3 runs) | Macro-F1 | **0.477** (rank 14 of 18) |
| Official Test — Bengali (best of 3 runs) | Macro-F1 | **0.472** (rank 14 of 18) |
| Hindi Test Predictions (500 comments) | Counts | 58 Favour · 75 Against · 367 None |
| Bengali Test Predictions (500 comments) | Counts | 46 Favour · 88 Against · 366 None |
