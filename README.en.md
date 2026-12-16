<p align="right"><a href="https://github.com/sebastiannati/sebastiannati/blob/main/README.md">🇫🇷 Version française</a> · <b>🇬🇧 English</b></p>
<h1 align="left"><strong>Sebastian NATI</strong></h1>
<p align="left"><sub>Data & AI Engineer · Collection, modelling, evaluation, dashboards: end to end</sub></p>
<p align="left">💼 <a href="https://www.linkedin.com/in/sebastian-nati/">LinkedIn</a> · 📧 <a href="mailto:sebastian.nati.02@gmail.com">sebastian.nati.02@gmail.com</a> · 📊 <a href="https://app.powerbi.com/view?r=eyJrIjoiYjdiNTQwNzQtNmM2Ny00Nzg0LWE0NmUtMjlkODkyZjVkZTFhIiwidCI6ImQyNDE1ZmFmLTk3NzMtNDJhNi1iNWJmLTczNzhkODM2MmEzYiJ9&pageName=99070c81b5b8ace035a5">Power BI dashboard</a></p>

Engineering graduate from **Polytech Sorbonne** (applied mathematics & computer science), with a specialisation in Data Science & AI at **Instituto Superior Técnico** in Lisbon. I design end-to-end Data & AI systems: collection, data quality, models, rigorous evaluation and reporting.

🔭 **Building**: [Career-RAG](https://github.com/sebastiannati/Career-RAG), a RAG assistant that will answer recruiters' questions about my background.<br>
🌱 **Exploring**: agentic systems, tool calling, LLM evaluation, MLOps/LLMOps.

## Featured projects

### 📊 [Job Market Intelligence](https://github.com/sebastiannati/Job-Market-Intelligence) — Analysing the Data & AI job market with a local LLM

> **Problem** · 2,472 free-text job ads that cannot be analysed as they are: inconsistent titles, implicit seniority, technologies buried in descriptions.<br>
> **Solution** · End-to-end pipeline: collection from 5 platforms → structured extraction with **Qwen3 14B** (Ollama), using versioned and evaluated prompts → Regex/NER/LLM normalisation → medallion architecture (ADLS Gen2, Databricks) → star schema → **Power BI**. A **FastAPI** service also analyses a single ad on demand with the same prompts.<br>
> **Results** · **89.9%** macro-F1 on job category classification (39 test ads). Across 1,970 ads, Python is requested in **50%** of them, and only **7.3%** target junior profiles.

<p align="center"><a href="https://app.powerbi.com/view?r=eyJrIjoiYjdiNTQwNzQtNmM2Ny00Nzg0LWE0NmUtMjlkODkyZjVkZTFhIiwidCI6ImQyNDE1ZmFmLTk3NzMtNDJhNi1iNWJmLTczNzhkODM2MmEzYiJ9&pageName=99070c81b5b8ace035a5"><img src="assets/powerbi_vue_ensemble.png" width="800" alt="Power BI dashboard: overview of the Data & AI job market (in French)"></a></p>

<details>
<summary><b>Details: LLM evaluation and market findings</b></summary>

<br>

| LLM evaluation (39 test ads) | Result |
|---|---:|
| Job category classification — macro-F1 | 89.9% |
| Seniority classification — macro-F1 | 86.5% (70.4% on validation) |
| Technology extraction — micro-F1 | 81.6% |
| Company name normalisation — accuracy | 100% (35 names) |

<sub>Exploratory results: small sample, prompts selected on this same test set. The seniority score is probably optimistic, given the gap with validation.</sub>

| Market (1,970 ads, 976 companies, Paris region, April 2026) | Result |
|---|---:|
| Most common job category | Data / AI Consultant (22.7%) |
| Most requested technologies | Python 50.4% · SQL 37.4% · Power BI 20.1% |
| Senior / Mid-level / Internship & apprenticeship / Junior | 38.6% / 37.9% / 16.2% / 7.3% |

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/docs/images/pipeline_illustration.png" width="800" alt="Pipeline architecture"></p>
<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/job_results.png" width="398" alt="Prompt evaluation: job category"> <img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/seniortity_results.png" width="398" alt="Prompt evaluation: seniority"></p>

</details>

`Python` `Ollama` `Qwen3` `spaCy` `FastAPI` `MongoDB` `ADLS Gen2` `Databricks` `SQL` `Power BI` · [Code](https://github.com/sebastiannati/Job-Market-Intelligence) · [LLM evaluation](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/llm_evaluation.md) · [Architecture](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/architecture.md) · [API](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/api.md)

### 🚗 [Driver drowsiness detection](https://github.com/sebastiannati/Projet-Industriel-Capgemini) — Academic project with an industry partner: Capgemini

> **Context** · Group project (2023-2024) that I picked up again on my own in 2026 to fix the evaluation method and improve the model.<br>
> **Problem** · The existing model reported an inflated score: clips from the same video ended up in both training and test sets (data leakage).<br>
> **Solution** · Validation redone by video (`StratifiedGroupKFold`); ~7,000 raw values per instance replaced with tsfresh descriptors; eye-openness threshold replaced with a 10-state Gaussian HMM (selected using BIC), used to derive PERCLOS, blinks and closure durations; feature selection and a tuned Random Forest.<br>
> **Results** · F1 of **0.556** (biased) versus **0.439 ± 0.036** (correct protocol): a lower but **reliable** score that reveals what the old protocol was hiding. Error analysis (confusion matrix, LDA) shows that the ceiling mostly comes from class overlap in the data, especially for the intermediate class.

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/signs_by_class_EAR_mean.png" width="800" alt="Mean eye openness (EAR) by drowsiness level"></p>

<details>
<summary><b>Details: validation and visualisations</b></summary>

<br>

| Cross-validation | Weighted F1 |
|---|---:|
| StratifiedKFold (split by instance, biased) | 0.556 ± 0.059 |
| StratifiedGroupKFold (split by video) | 0.439 ± 0.036 |

<sub>Grouping by video does not by itself guarantee separation by subject.</sub>

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/hmm_states_kss8-9_F_rldd_12-10.png" width="800" alt="Eye closure states identified by the HMM"></p>
<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/lda_projection.png" width="436" alt="LDA projection"> <img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/confusion_matrix_normalized_best_model.png" width="360" alt="Confusion matrix"></p>

</details>

`OpenCV` `MediaPipe` `scikit-learn` `tsfresh` `HMM` · [Code](https://github.com/sebastiannati/Projet-Industriel-Capgemini) · [Notebook](https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/train_RF_enhanced.ipynb)

### 🫀 [ECG Denoising](https://github.com/sebastiannati/ECG_Denoising) — Denoising cardiac signals with Deep Learning

> **Problem** · 12-lead ECGs are disturbed by power-line interference, baseline wander, and muscle or motion artifacts.<br>
> **Solution** · Simulation of 5 noise types (power line, baseline wander, EMG, electrode artifacts, Gaussian noise), followed by a configurable 1D convolutional autoencoder (PyTorch) and hyperparameter search.<br>
> **Results** · After fixing a bug in the noisy data generation, random search over **57 configurations** and retraining of the best model: mean SNR from **15.83 dB to 17.54 dB** on the test set. Baseline wander remains the least well removed noise. Experimental project, not for clinical use.

<p align="center"><img src="assets/ecg_denoising_comparaison.png" width="800" alt="Test ECG, leads I to III: denoised signal compared with the original signal (left) and the noisy signal (right)"></p>
<p align="center"><sub>Leads I to III of 12, 5 noise types mixed at 5 dB (12.6 dB after denoising) · Left: <b>original</b> (blue) and <b>denoised</b> (orange) · Right: <b>noisy</b> (grey) and <b>denoised</b> (orange) · 12 leads, with the test set noise (PDF): <a href="https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/results/100/original_vs_denoised_test.pdf">original / denoised</a>, <a href="https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/results/100/noisy_vs_denoised_test.pdf">noisy / denoised</a></sub></p>

`PyTorch` `NumPy` `Conv1D` · [Code](https://github.com/sebastiannati/ECG_Denoising) · [Model](https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/DAE.py)

### 🪐 [Mars crater segmentation](https://github.com/Seb65789/Lisboa-Machine-Learning-Project) — Computer Vision, Instituto Superior Técnico

> **Problem** · Automatically locate impact craters in satellite images of Mars (48×48 px), pixel by pixel, even though crater pixels are a small minority.<br>
> **Solution** · U-Net (Keras) trained on full images, compared with a CNN on 7×7 patches around each pixel and with a combination of both; early stopping and learning rate reduction.<br>
> **Results** · The U-Net alone achieved the best measured score: **0.80 balanced accuracy** and 0.70 F1 on 110 validation images, versus 0.71 balanced accuracy for the U-Net + patch CNN combination. On the test set, it also outlines overlapping craters.

<p align="center"><img src="assets/mars_craters_unet.png" width="800" alt="Martian crater segmentation with U-Net: image, reference mask, prediction and contours on the test set"></p>

`TensorFlow/Keras` `U-Net` `CNN` · Group project · [Notebook](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part_2/Classification_Problem_2/Classification_PB_2.ipynb)

<details>
<summary><b>Other projects (academic)</b></summary>

<br>

- **[Mars image classification](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part_2/Classification_Problem_1/Clasification_problem1.ipynb)** (IST Lisbon): crater or no crater, imbalanced classes (under/oversampling), MLP, Random Forest and CNN, pseudo-labelling of an unlabelled set.
- **[System identification](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part%201/ARX_model.ipynb)** (IST Lisbon): ARX models and linear regression.
- **[Deep Learning from scratch](https://github.com/Seb65789/Lisboa_Deep_Learning)** (IST Lisbon): perceptron, logistic regression and MLP implemented by hand, then PyTorch.
- **[OlympiFit Challenge](https://github.com/Seb65789/Olympifit-Challenge)**: C++/SFML video game, object-oriented programming.

</details>

## Experience

**Data&Data** — Data Analyst / Data Engineer · *09/2025 – 03/2026*
- Rebuilt a Python data collection tool (Selenium → Playwright, OOP, tests), validated with paired statistical tests: missing data rate cut from **18% to 4%** and extraction time reduced by **10%**.
- Maintained 3 Power BI dashboards and SQL quality checks (Azure SQL): monthly monitoring of **300,000+ product references**, **500+ websites** and **30+ clients**.

**LIP6** — Research internship · *06/2025 – 08/2025*
- Interactions between AI and blockchain (LightChain project): literature review and scientific writing.

## Stack

| | |
|---|---|
| **ML / DL** | Python, NumPy, Pandas, scikit-learn, PyTorch, TensorFlow/Keras, OpenCV, MediaPipe · CNN, U-Net, autoencoders, HMM, Random Forest |
| **Generative AI** | Ollama, Qwen3, spaCy (NER), structured extraction, prompt evaluation and versioning |
| **Data Engineering** | SQL, Playwright, FastAPI, MongoDB, Databricks, ADLS Gen2, Azure SQL, Parquet |
| **BI & tools** | Power BI, dimensional modelling, Git, Linux, Claude Code, C/C++ |
| **Fundamentals** | Probability, statistics, optimisation, signal processing |

## Education & certifications

**Polytech Sorbonne** — Engineering degree (French *diplôme d'ingénieur*), Applied Mathematics and Computer Science · *2026*  
**Instituto Superior Técnico, Lisbon** — Erasmus exchange, Data Science & AI  
**Microsoft Certified: Azure Data Fundamentals** · **TOEIC 905/990**

<sub>Earlier academic projects: [second GitHub account](https://github.com/Seb65789).</sub>
