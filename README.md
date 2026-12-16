<p align="right"><b>🇫🇷 Français</b> · <a href="https://github.com/sebastiannati/sebastiannati/blob/main/README.en.md">🇬🇧 English version</a></p>
<h1 align="left"><strong>Sebastian NATI</strong></h1>
<p align="left"><sub>Ingénieur Data & IA · Collecte, modèle, évaluation, dashboard : de bout en bout</sub></p>
<p align="left">💼 <a href="https://www.linkedin.com/in/sebastian-nati/">LinkedIn</a> · 📧 <a href="mailto:sebastian.nati.02@gmail.com">sebastian.nati.02@gmail.com</a> · 📊 <a href="https://app.powerbi.com/view?r=eyJrIjoiYjdiNTQwNzQtNmM2Ny00Nzg0LWE0NmUtMjlkODkyZjVkZTFhIiwidCI6ImQyNDE1ZmFmLTk3NzMtNDJhNi1iNWJmLTczNzhkODM2MmEzYiJ9&pageName=99070c81b5b8ace035a5">Dashboard Power BI</a></p>

Ingénieur **Polytech Sorbonne** (mathématiques appliquées & informatique) avec une spécialisation Data Science & IA à l'**Instituto Superior Técnico** de Lisbonne. Je conçois des systèmes Data & IA de bout en bout : collecte, qualité des données, modèles, évaluation rigoureuse et restitution.

🔭 **En construction** : [Career-RAG](https://github.com/sebastiannati/Career-RAG), un assistant RAG qui répondra aux questions des recruteurs sur mon parcours.<br>
🌱 **En exploration** : systèmes agentiques, tool calling, évaluation de LLM, MLOps/LLMOps.

## Projets phares

### 📊 [Job Market Intelligence](https://github.com/sebastiannati/Job-Market-Intelligence) — Analyser le marché de l'emploi Data & IA avec un LLM local

> **Problème** · 2 472 offres d'emploi en texte libre, impossibles à analyser telles quelles : intitulés hétérogènes, séniorité implicite, technologies noyées dans les descriptions.<br>
> **Solution** · Pipeline de bout en bout : collecte sur 5 plateformes → extraction structurée par **Qwen3 14B** (Ollama) avec prompts versionnés et évalués → normalisation Regex/NER/LLM → architecture médaillon (ADLS Gen2, Databricks) → modèle en étoile → **Power BI**. Une API **FastAPI** analyse aussi une offre à la demande avec les mêmes prompts.<br>
> **Résultats** · Macro-F1 de **89,9 %** sur la classification du métier (39 offres de test). Sur 1 970 offres, Python est demandé dans **50 %** d'entre elles, et seulement **7,3 %** s'adressent à des profils junior.

<p align="center"><a href="https://app.powerbi.com/view?r=eyJrIjoiYjdiNTQwNzQtNmM2Ny00Nzg0LWE0NmUtMjlkODkyZjVkZTFhIiwidCI6ImQyNDE1ZmFmLTk3NzMtNDJhNi1iNWJmLTczNzhkODM2MmEzYiJ9&pageName=99070c81b5b8ace035a5"><img src="assets/powerbi_vue_ensemble.png" width="800" alt="Dashboard Power BI — vue d'ensemble du marché Data & IA"></a></p>

<details>
<summary><b>Détails : évaluation du LLM et constats sur le marché</b></summary>

<br>

| Évaluation LLM (39 offres de test) | Résultat |
|---|---:|
| Classification du métier — macro-F1 | 89,9 % |
| Classification de la séniorité — macro-F1 | 86,5 % (70,4 % en validation) |
| Extraction des technologies — F1 micro | 81,6 % |
| Normalisation des entreprises — accuracy | 100 % (35 noms) |

<sub>Résultats exploratoires : échantillon limité, prompts sélectionnés sur ce même jeu de test. Le score de séniorité est probablement optimiste, vu l'écart avec la validation.</sub>

| Marché (1 970 offres, 976 entreprises, Île-de-France, avril 2026) | Résultat |
|---|---:|
| Métier le plus représenté | Consultant Data / IA (22,7 %) |
| Technologies les plus demandées | Python 50,4 % · SQL 37,4 % · Power BI 20,1 % |
| Senior / Intermédiaire / Stage-Alternance / Junior | 38,6 % / 37,9 % / 16,2 % / 7,3 % |

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/docs/images/pipeline_illustration.png" width="800" alt="Architecture du pipeline"></p>
<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/job_results.png" width="398" alt="Évaluation des prompts — métier"> <img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/seniortity_results.png" width="398" alt="Évaluation des prompts — séniorité"></p>

</details>

`Python` `Ollama` `Qwen3` `spaCy` `FastAPI` `MongoDB` `ADLS Gen2` `Databricks` `SQL` `Power BI` · [Code](https://github.com/sebastiannati/Job-Market-Intelligence) · [Évaluation LLM](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/llm_evaluation.md) · [Architecture](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/architecture.md) · [API](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/api.md)

### 🚗 [Détection de la somnolence au volant](https://github.com/sebastiannati/Projet-Industriel-Capgemini) — Projet académique en collaboration avec un partenaire industriel : Capgemini

> **Contexte** · Projet de groupe (2023-2024), que j'ai repris seul en 2026 pour corriger la méthode d'évaluation et améliorer le modèle.<br>
> **Problème** · Le modèle existant affichait un score surestimé : des extraits d'une même vidéo se retrouvaient à la fois en entraînement et en test (fuite de données).<br>
> **Solution** · Validation refaite par vidéo (`StratifiedGroupKFold`) ; ~7 000 valeurs brutes par instance remplacées par des descripteurs tsfresh ; seuil d'ouverture des yeux remplacé par un HMM gaussien à 10 états (choisi via le BIC), d'où PERCLOS, clignements et durées de fermeture ; sélection de features et Random Forest optimisé.<br>
> **Résultats** · F1 de **0,556** (biaisé) contre **0,439 ± 0,036** (protocole correct) : un score plus bas mais **fiable**, qui révèle ce que l'ancien protocole cachait. L'analyse des erreurs (matrice de confusion, LDA) montre que le plafond vient surtout du chevauchement des classes dans les données, en particulier la classe intermédiaire.

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/signs_by_class_EAR_mean.png" width="800" alt="Ouverture moyenne des yeux (EAR) selon le niveau de somnolence"></p>

<details>
<summary><b>Détails : validation et visualisations</b></summary>

<br>

| Validation croisée | F1 weighted |
|---|---:|
| StratifiedKFold (split par instance, biaisé) | 0,556 ± 0,059 |
| StratifiedGroupKFold (split par vidéo) | 0,439 ± 0,036 |

<sub>Le regroupement par vidéo ne garantit pas à lui seul une séparation par sujet.</sub>

<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/hmm_states_kss8-9_F_rldd_12-10.png" width="800" alt="États de fermeture des yeux identifiés par HMM"></p>
<p align="center"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/lda_projection.png" width="436" alt="Projection LDA"> <img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/confusion_matrix_normalized_best_model.png" width="360" alt="Matrice de confusion"></p>

</details>

`OpenCV` `MediaPipe` `scikit-learn` `tsfresh` `HMM` · [Code](https://github.com/sebastiannati/Projet-Industriel-Capgemini) · [Notebook](https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/train_RF_enhanced.ipynb)

### 🫀 [ECG Denoising](https://github.com/sebastiannati/ECG_Denoising) — Débruitage de signaux cardiaques par Deep Learning

> **Problème** · Les ECG à 12 dérivations sont perturbés par le secteur, la dérive de la ligne de base et les artefacts musculaires ou de mouvement.<br>
> **Solution** · Simulation de 5 types de bruit (secteur, dérive de ligne de base, EMG, artefacts d'électrode, bruit gaussien), puis autoencodeur convolutif 1D paramétrable (PyTorch) et recherche d'hyperparamètres.<br>
> **Résultats** · Après correction d'un bug dans la génération des données bruitées, random search sur **57 configurations** et réentraînement du meilleur modèle : SNR moyen de **15,83 dB → 17,54 dB** sur le jeu de test. La dérive de la ligne de base reste le bruit le moins bien supprimé. Projet expérimental, non clinique.

<p align="center"><img src="assets/ecg_denoising_comparaison.png" width="800" alt="ECG de test, dérivations I à III : signal débruité comparé au signal original (à gauche) et au signal bruité (à droite)"></p>
<p align="center"><sub>Dérivations I à III sur 12, 5 types de bruit mélangés à 5 dB (12,6 dB après débruitage) · À gauche : <b>original</b> (bleu) et <b>débruité</b> (orange) · À droite : <b>bruité</b> (gris) et <b>débruité</b> (orange) · 12 dérivations, avec le bruit du jeu de test (PDF) : <a href="https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/results/100/original_vs_denoised_test.pdf">original / débruité</a>, <a href="https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/results/100/noisy_vs_denoised_test.pdf">bruité / débruité</a></sub></p>

`PyTorch` `NumPy` `Conv1D` · [Code](https://github.com/sebastiannati/ECG_Denoising) · [Modèle](https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/DAE.py)

### 🪐 [Segmentation de cratères sur Mars](https://github.com/Seb65789/Lisboa-Machine-Learning-Project) — Computer Vision, Instituto Superior Técnico

> **Problème** · Repérer automatiquement les cratères d'impact sur des images satellite de Mars (48×48 px), pixel par pixel, alors que les pixels de cratère sont très minoritaires.<br>
> **Solution** · U-Net (Keras) entraîné sur les images complètes, comparé à un CNN sur des patchs 7×7 autour de chaque pixel et à une combinaison des deux ; early stopping et réduction du learning rate.<br>
> **Résultats** · C'est le U-Net seul qui obtient le meilleur score mesuré : **balanced accuracy 0,80** et F1 0,70 sur 110 images de validation, contre 0,71 de balanced accuracy pour la combinaison U-Net + CNN par patchs. Sur le jeu de test, il délimite aussi des cratères qui se chevauchent.

<p align="center"><img src="assets/mars_craters_unet.png" width="800" alt="Segmentation de cratères martiens par U-Net : image, masque de référence, prédiction et contours sur le jeu de test"></p>

`TensorFlow/Keras` `U-Net` `CNN` · Projet de groupe · [Notebook](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part_2/Classification_Problem_2/Classification_PB_2.ipynb)

<details>
<summary><b>Autres projets (académiques)</b></summary>

<br>

- **[Classification d'images de Mars](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part_2/Classification_Problem_1/Clasification_problem1.ipynb)** (IST Lisbonne) : avec ou sans cratère, classes déséquilibrées (sous/sur-échantillonnage), MLP, Random Forest et CNN, pseudo-labellisation d'un jeu non annoté.
- **[Identification de systèmes](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part%201/ARX_model.ipynb)** (IST Lisbonne) : modèles ARX et régression linéaire.
- **[Deep Learning from scratch](https://github.com/Seb65789/Lisboa_Deep_Learning)** (IST Lisbonne) : perceptron, régression logistique et MLP implémentés à la main, puis PyTorch.
- **[OlympiFit Challenge](https://github.com/Seb65789/Olympifit-Challenge)** : jeu vidéo en C++/SFML, programmation orientée objet.

</details>

## Expérience

**Data&Data** — Data Analyst / Data Engineer · *09/2025 – 03/2026*
- Refonte d'un outil de collecte Python (Selenium → Playwright, POO, tests) validée par des tests statistiques appariés : taux de données manquantes réduit de **18 % à 4 %** et temps d'extraction réduit de **10 %**.
- Maintenance de 3 dashboards Power BI et contrôles qualité SQL (Azure SQL) : suivi mensuel de **300 000+ références**, **500+ sites** et **30+ clients**.

**LIP6** — Stage de recherche · *06/2025 – 08/2025*
- Interactions entre IA et blockchain (projet LightChain) : synthèse bibliographique et rédaction scientifique.

## Stack

| | |
|---|---|
| **ML / DL** | Python, NumPy, Pandas, scikit-learn, PyTorch, TensorFlow/Keras, OpenCV, MediaPipe · CNN, U-Net, autoencodeurs, HMM, Random Forest |
| **IA générative** | Ollama, Qwen3, spaCy (NER), extraction structurée, évaluation et versionnement de prompts |
| **Data Engineering** | SQL, Playwright, FastAPI, MongoDB, Databricks, ADLS Gen2, Azure SQL, Parquet |
| **BI & outils** | Power BI, modélisation dimensionnelle, Git, Linux, Claude Code, C/C++ |
| **Fondamentaux** | Probabilités, statistiques, optimisation, traitement du signal |

## Formation & certifications

**Polytech Sorbonne** — Diplôme d'ingénieur, Mathématiques appliquées et informatique numérique · *2026*  
**Instituto Superior Técnico, Lisbonne** — Erasmus, Data Science & IA  
**Microsoft Certified: Azure Data Fundamentals** · **TOEIC 905/990**

<sub>Projets académiques historiques : [second compte GitHub](https://github.com/Seb65789).</sub>
