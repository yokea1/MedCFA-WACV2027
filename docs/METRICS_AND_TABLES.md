# MedCFA · Manuscript Tables 1–4

**Source:** Accepted MedCFA WACV 2027 manuscript (`01326.pdf`, pp. 6–7). The following transcribes the accepted-manuscript tables; values are not re-estimated. The camera-ready version may supersede this transcription.

**Units:** Tables 1 and 4 report percentages. Tables 2 and 3 report Recall and Δ-Flip in percentages, but SCI and its 95% CI on the 0–1 scale. SCI = Recall (proportion) − matched-patch Δ-Flip (proportion). **SCI is an audit warning summary, not a metric to maximize.**

## Table 1 · Classification performance (%)

**CheXlocalize**

| Model | Accuracy | Precision | Recall | Specificity | F1 |
|:--|--:|--:|--:|--:|--:|
| Qwen2.5-VL | 55.65 | 61.08 | 31.17 | 80.13 | 41.28 |
| Qwen3-VL | 72.34 | 75.28 | 66.52 | 78.16 | 70.63 |
| HuatuoGPT-Vision | 61.53 | 66.46 | 46.54 | 76.51 | 54.74 |
| MedGemma | 67.01 | 81.38 | 44.13 | 89.90 | 57.22 |
| InternVL3 | 76.73 | 72.99 | 84.85 | 68.61 | 78.48 |
| LLaVA-Med | 51.43 | 52.49 | 30.08 | 72.78 | 38.24 |

**ChestX-Det10**

| Model | Accuracy | Precision | Recall | Specificity | F1 |
|:--|--:|--:|--:|--:|--:|
| Qwen2.5-VL | 55.28 | 63.68 | 24.59 | 85.98 | 35.48 |
| Qwen3-VL | 57.72 | 61.73 | 40.65 | 74.80 | 49.02 |
| HuatuoGPT-Vision | 58.33 | 68.92 | 30.35 | 86.31 | 42.14 |
| MedGemma | 63.89 | 72.83 | 44.31 | 83.47 | 55.10 |
| InternVL3 | 54.57 | 60.00 | 27.44 | 81.71 | 37.66 |
| LLaVA-Med | 56.33 | 55.22 | 67.01 | 45.66 | 60.54 |

## Table 2 · CheXlocalize grounding results

| Model | Recall (%) | Δ-Flip MP (%) | Δ-Flip Zero (%) | Δ-Flip Blur (%) | SCI [95% CI] |
|:--|--:|--:|--:|--:|:--|
| InternVL3 | 84.85 | 7.89 | 28.46 | 26.00 | +0.770 [+0.728, +0.810] |
| LLaVA-Med | 30.08 | 1.46 | 3.28 | 3.28 | +0.286 [+0.241, +0.326] |
| Qwen3-VL | 66.52 | 41.91 | 60.07 | 62.38 | +0.246 [+0.175, +0.315] |
| HuatuoGPT-Vision | 46.54 | 46.23 | 87.50 | 87.26 | +0.003 [−0.076, +0.082] |
| MedGemma | 44.13 | 45.27 | 73.13 | 74.63 | −0.011 [−0.093, +0.069] |
| Qwen2.5-VL | 31.17 | 41.55 | 87.68 | 89.08 | −0.104 [−0.190, −0.019] |

## Table 3 · ChestX-Det10 grounding results

| Model | Recall (%) | Δ-Flip MP (%) | Δ-Flip Zero (%) | Δ-Flip Blur (%) | SCI [95% CI] |
|:--|--:|--:|--:|--:|:--|
| LLaVA-Med | 67.01 | 7.89 | 17.5 | 11.9 | +0.591 [+0.550, +0.632] |
| Qwen3-VL | 40.65 | 15.17 | 24.2 | 19.7 | +0.255 [+0.202, +0.310] |
| MedGemma | 44.31 | 35.17 | 31.3 | 27.1 | +0.091 [+0.029, +0.155] |
| InternVL3 | 27.44 | 19.01 | 12.6 | 14.3 | +0.084 [+0.025, +0.144] |
| HuatuoGPT-Vision | 30.35 | 47.77 | 58.3 | 52.9 | −0.174 [−0.245, −0.103] |
| Qwen2.5-VL | 24.59 | 42.42 | 54.5 | 43.0 | −0.178 [−0.253, −0.107] |

## Table 4 · Artifact-Flip on CheXlocalize negatives (%)

**Definition:** Among negative examples originally predicted No, the fraction flipping to Yes after applying the given operator. This differs in both denominator and transition direction from Δ-Flip.

| Model | MP | Zero | Blur |
|:--|--:|--:|--:|
| Qwen2.5-VL | 12.44 | 0.80 | 0.48 |
| Qwen3-VL | 21.97 | 7.21 | 7.87 |
| HuatuoGPT-Vision | 8.62 | 0.82 | 0.82 |
| MedGemma | 2.95 | 0.39 | 0.39 |
| InternVL3 | 50.72 | 11.59 | 13.04 |
| LLaVA-Med | 0.78 | 0.47 | 0.31 |

## Interpretation safeguards

- Δ-Flip operates on originally **correct positive** predictions that change Yes → No after a localized intervention.
- Artifact-Flip probes originally **negative** samples that change No → Yes, indicating the intervention can itself produce a model response change.
- SCI combines Recall and MP Δ-Flip; a large SCI can be confounded by yes-bias. SCI is **not** proof of correct or incorrect grounding.
- Per-pathology Figure 3 contains cells with fewer than 10 positive predictions, marked with an asterisk.
