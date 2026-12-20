<h1 align="center">Do Medical VLMs Look at the Lesion?</h1>
<h3 align="center">A Lesion-Localized Counterfactual Audit of Chest X-Ray VLMs</h3>

<p align="center"><strong>WACV 2027 &nbsp; · &nbsp; Accepted Paper</strong></p>

<p align="center">
  <strong>Yuke He</strong><sup>1,2</sup> · <strong>Liang Fan</strong><sup>3</sup> · <strong>Yusheng Tan</strong><sup>4</sup> · <strong>Yuxiang Wei</strong><sup>5</sup><br>
  <strong>Yanteng Zhang</strong><sup>6</sup> · <strong>Qishi Zhan</strong><sup>7</sup> · <strong>Liang Chen</strong><sup>8</sup> · <strong>Qizhen Lan</strong><sup>9,†</sup>
</p>

<p align="center">
<sub>1 Carnegie Mellon University · 2 University of Alabama at Birmingham · 3 Loughborough University<br>
4 Washington University in St. Louis · 5 Georgia Institute of Technology · 6 TReNDS Center (GSU, GaTech, Emory)<br>
7 Marquette University · 8 Sun Yat-sen University · 9 University of Texas Health Science Center at Houston</sub>
</p>

<p align="center">
<strong>Contact:</strong> Yuke He — <a href="mailto:heyukeyoke@gmail.com">heyukeyoke@gmail.com</a><br>
<strong>Corresponding author:</strong> Qizhen Lan — <a href="mailto:qizhen.lan@uth.tmc.edu">qizhen.lan@uth.tmc.edu</a>
</p>

<p align="center">
<strong>Paper: coming soon</strong> &nbsp; · &nbsp;
<a href="https://github.com/yokea1/MedCFA-WACV2027"><strong>Code repository</strong></a> (release preparation) &nbsp; · &nbsp;
<strong>Supplementary: coming soon</strong>
</p>

<p align="center"><a href="#overview">Overview</a> · <a href="#method">Method</a> · <a href="#main-results">Results</a> · <a href="#robustness-and-consistency">Analysis</a> · <a href="#reproduction">Reproduction</a> · <a href="#citation">Citation</a></p>

---

## Overview

**A correct diagnosis does not necessarily mean the model used the annotated lesion.** MedCFA is a **training-free, lesion-localized counterfactual audit** of chest X-ray vision-language models (VLMs). It holds the pathology question fixed, replaces the radiologist-annotated lesion region, and measures whether an originally correct positive prediction changes.

**6 open-source VLMs** · **2 datasets** (CheXlocalize and ChestX-Det10) · **4,774 image–pathology pairs** · **≈115,000 model forward passes**

**Audit workflow:** Original chest X-ray and unchanged pathology question → annotated lesion-region replacement (Matched-Patch, Zero or Blur) → prediction comparison → population-level metrics and query-level CCF review.

<p align="center"><img src="assets/figures/figure1.png" alt="Figure 1: MedCFA lesion-localized counterfactual audit workflow" width="850"></p>
<p align="center"><em>Figure 1. MedCFA overview: lesion-region replacement with an unchanged diagnostic question, followed by population-level and per-query audit readouts.</em></p>

### Key observations

- **Accuracy and lesion-localized sensitivity can diverge.** On CheXlocalize, **InternVL3** obtains **76.73% accuracy**, but its matched-patch **Δ-Flip is 7.89%** among originally correct positive predictions.
- **Intervention choice matters.** For InternVL3 on CheXlocalize, Δ-Flip is **28.46% (Zero)**, **26.00% (Blur)**, and **7.89% (Matched-Patch)**; these operators are not interchangeable.
- **Response bias and artifacts require caution.** On ChestX-Det10, LLaVA-Med's **67.01% recall** comes with **45.66% specificity** and **7.89% MP Δ-Flip**. On CheXlocalize negative samples, InternVL3 has **50.72% matched-patch Artifact-Flip**. Neither a large SCI nor a small Δ-Flip alone proves whether a model is grounded.

## Method

Three interventions operate on the **same annotated bounding box** and keep the original pathology question unchanged:

| Operator | Local change | Audit role |
|:--|:--|:--|
| **Matched-Patch (MP)** | Replace the region with a same-location patch from a fixed healthy reference image | Primary probe |
| **Zero** | Fill the region with neutral gray | Artifact-sensitive control |
| **Blur** | Blur the region, reducing local texture | Operator-sensitivity control |

**Reported readouts**

- **Δ-Flip**: among *originally correct positive predictions*, the proportion changing **Yes → No** after lesion replacement. It measures response sensitivity to a specific intervention, not a complete causal account of what the model observes.
- **SCI** (*Spurious Confidence Index*): **Recall − Δ-Flip_MP**, using proportions on a 0–1 scale. **Higher SCI is a larger warning gap, not better grounding**; pathology-localized yes-bias can inflate it.
- **CCF** (*Counterfactual-Consistency Flagging*): groups original → matched-patch responses into **Y→Y, Y→N, N→Y, N→N**. Y→Y and N→Y are *needs-review* behavior states, not automatic clinical-error labels.

## Main results

### Accuracy versus lesion-localized response sensitivity

**Figure 2 (manuscript):** Accuracy versus matched-patch Δ-Flip across six models and two datasets, plotted on a proportion scale. The corresponding key values and full results are reported in the tables below.

<p align="center"><img src="assets/figures/figure2.png" alt="Figure 2: Accuracy versus matched-patch Delta-Flip across CheXlocalize and ChestX-Det10" width="560"></p>

### Selected comparisons

The compact table highlights representative contrasts rather than a model leaderboard. **Accuracy, Recall and MP Δ-Flip are percentages; SCI is on a 0–1 scale.**

| Dataset | Model | Accuracy (%) | Recall (%) | MP Δ-Flip (%) | SCI |
|:--|:--|--:|--:|--:|--:|
| CheXlocalize | **InternVL3** | **76.73** | 84.85 | **7.89** | +0.770 |
| CheXlocalize | HuatuoGPT-Vision | 61.53 | 46.54 | 46.23 | +0.003 |
| ChestX-Det10 | **LLaVA-Med** | 56.33 | 67.01 | **7.89** | +0.591 |
| ChestX-Det10 | HuatuoGPT-Vision | 58.33 | 30.35 | 47.77 | −0.174 |

The low MP Δ-Flip for InternVL3 and LLaVA-Med is **not by itself a proof of absent lesion dependence**. Alternative evidence, class-wise positive-response bias, and intervention artifacts can all affect the result.

<details>
<summary><strong>View all 6 models on both datasets · Accuracy, Recall, MP Δ-Flip, SCI and 95% CI</strong></summary>

The tables below combine **Accuracy from manuscript Table 1** with **Recall, MP Δ-Flip, and SCI from manuscript Tables 2–3**. SCI intervals are the bootstrap **95% CIs reported in the manuscript**. Do not rank models as "better" using SCI.

**CheXlocalize**

| Model | Acc (%) | Recall (%) | MP Δ-Flip (%) | SCI [95% CI] |
|:--|--:|--:|--:|:--|
| InternVL3 | 76.73 | 84.85 | 7.89 | +0.770 [+0.728, +0.810] |
| LLaVA-Med | 51.43 | 30.08 | 1.46 | +0.286 [+0.241, +0.326] |
| Qwen3-VL | 72.34 | 66.52 | 41.91 | +0.246 [+0.175, +0.315] |
| HuatuoGPT-Vision | 61.53 | 46.54 | 46.23 | +0.003 [−0.076, +0.082] |
| MedGemma | 67.01 | 44.13 | 45.27 | −0.011 [−0.093, +0.069] |
| Qwen2.5-VL | 55.65 | 31.17 | 41.55 | −0.104 [−0.190, −0.019] |

**ChestX-Det10**

| Model | Acc (%) | Recall (%) | MP Δ-Flip (%) | SCI [95% CI] |
|:--|--:|--:|--:|:--|
| LLaVA-Med | 56.33 | 67.01 | 7.89 | +0.591 [+0.550, +0.632] |
| Qwen3-VL | 57.72 | 40.65 | 15.17 | +0.255 [+0.202, +0.310] |
| MedGemma | 63.89 | 44.31 | 35.17 | +0.091 [+0.029, +0.155] |
| InternVL3 | 54.57 | 27.44 | 19.01 | +0.084 [+0.025, +0.144] |
| HuatuoGPT-Vision | 58.33 | 30.35 | 47.77 | −0.174 [−0.245, −0.103] |
| Qwen2.5-VL | 55.28 | 24.59 | 42.42 | −0.178 [−0.253, −0.107] |

For complete classification metrics and the Zero/Blur analyses, see **[Manuscript Tables 1–4 (transcribed)](docs/METRICS_AND_TABLES.md)**.

</details>

## Robustness and consistency

### Operator choice and artifact controls

**An intervention can introduce its own signal.** Manuscript Table 4 evaluates negative CheXlocalize pairs and measures the proportion that switch **No → Yes** after replacement (Artifact-Flip). InternVL3 has **50.72%** under MP, versus **11.59%** for Zero and **13.04%** for Blur. That is a key caveat when interpreting matched-patch sensitivity.

<details>
<summary><strong>Show original Table 4 data · Artifact-Flip on CheXlocalize negatives (%)</strong></summary>

| Model | MP | Zero | Blur |
|:--|--:|--:|--:|
| Qwen2.5-VL | 12.44 | 0.80 | 0.48 |
| Qwen3-VL | 21.97 | 7.21 | 7.87 |
| HuatuoGPT-Vision | 8.62 | 0.82 | 0.82 |
| MedGemma | 2.95 | 0.39 | 0.39 |
| InternVL3 | **50.72** | 11.59 | 13.04 |
| LLaVA-Med | 0.78 | 0.47 | 0.31 |

These are negative-pair **No → Yes** transitions, not the positive-pair **Yes → No** transitions used for Δ-Flip.

</details>

### Pathology-level differences

Manuscript Figure 3 shows substantial variation in matched-patch sensitivity by pathology on ChestX-Det10. Asterisks mark cells with **fewer than 10 original positive predictions** and warrant caution.

<p align="center"><img src="assets/figures/figure3.png" alt="Figure 3: Per-pathology matched-patch Delta-Flip heatmap on ChestX-Det10" width="760"></p>
<p align="center"><em>Figure 3. Pathology-level matched-patch sensitivity on ChestX-Det10. Asterisks indicate fewer than 10 original positive predictions.</em></p>

### Per-query counterfactual consistency

CCF reports query-level response patterns, complementary to aggregate flip rates. The manuscript reports **85.8%** of InternVL3's positive audit queries flagged as needs-review on CheXlocalize and **69.0%** for LLaVA-Med on ChestX-Det10. **These are review flags, not clinical error rates.**

**Figure 4 (manuscript):** CCF needs-review rates by model and benchmark. The paper reports both the share flagged for review and the share in the shortcut-Yes category; these are behavioral flags, not clinical error rates.

<p align="center"><img src="assets/figures/figure4.png" alt="Figure 4: CCF needs-review and shortcut-Yes rates for both datasets" width="760"></p>

### Qualitative example · same patient, different model behavior

The same CheXlocalize cardiomegaly counterfactual produces **Yes → No** for HuatuoGPT-Vision and **Yes → Yes** for InternVL3. Persistence is a review signal, not definitive proof of missing lesion use.

<p align="center"><img src="assets/figures/figure-s3.png" alt="Supplementary Figure S3: same cardiomegaly case before and after lesion replacement with different model responses" width="760"></p>
<p align="center"><em>Supplementary Figure S3. Same counterfactual, different model behavior. Case from CheXlocalize (CheXpert).</em></p>

## Reproduction

The [public repository](https://github.com/yokea1/MedCFA-WACV2027) currently contains evaluation and inference scripts, configurations, pair metadata and result summaries. **The repository is a research snapshot undergoing release cleanup, not yet a clean-machine-tested, one-command reproducibility package.**

```text
medcfa/
├── code/           # lesion interventions and CCF utilities
├── configs/        # model YAML configurations
├── data/           # manifests / metadata; no raw medical images
├── results/        # stored predictions and aggregate outputs
├── scripts/        # evaluation, bootstrap and bias diagnostics
├── requirements.txt
└── environment.yml
```

The existing analysis scripts include `scripts/eval_classification_with_negative.py`, `scripts/eval_chestxdet10_flip_all.py`, `scripts/bootstrap_ci.py`, and `scripts/diagnose_yes_rate.py`. These are **entry points**, not verified stand-alone commands. Dataset/model setup and environment-specific paths require review before running them.

**Release and data notes:** No medical-image dataset is distributed here. The selected illustrative panels in the manuscript figures remain subject to their original dataset terms. Researchers must access datasets under the original license terms. Public paper and supplementary links will be added when available. Some results and source code are already visible in the repository; their documentation, path hygiene and permissions are being reviewed. Figure assets reproduce the accepted manuscript and supplementary material; the CheXlocalize case in Supplementary Figure S3 uses CheXpert imagery. See the original datasets: [CheXlocalize](https://aimi.stanford.edu/datasets/chexlocalize) and [ChestX-Det10](https://github.com/Deepwise-AILab/ChestX-Det10-Dataset).

## Citation

**MedCFA:** *Do Medical VLMs Look at the Lesion? A Lesion-Localized Counterfactual Audit of Chest X-Ray VLMs* — **WACV 2027 (accepted)**.

A verified paper URL, official proceedings metadata, and publication-ready BibTeX will be added when publicly available.

---

<p align="center"><sub>MedCFA audits behavioral sensitivity under defined lesion-region interventions. It is not a clinical diagnostic tool, and its readouts are not definitive evidence of a model's internal causal mechanism.</sub></p>

