<h1 align="center">Sebastian NATI</h1>
<p align="center"><strong>Ingénieur Data & IA | Applied Mathematics · Machine Learning · AI Engineering</strong></p>
<p align="center">Polytech Sorbonne · Instituto Superior Técnico, Lisbonne · Microsoft Azure Data Fundamentals</p>
<p align="center"><a href="https://github.com/Seb65789">Projets académiques — second compte GitHub</a></p>

## À propos

Ingénieur diplômé de Polytech Sorbonne en mathématiques appliquées et informatique numérique, spécialisé en Data Science et intelligence artificielle lors d'un échange à l'Instituto Superior Técnico de Lisbonne.

Je m'intéresse à la conception de systèmes Data & IA de bout en bout : comprendre le problème, préparer les données, construire et évaluer les modèles, puis intégrer les solutions dans des pipelines exploitables. Mon expérience en Data Engineering et mes projets de Machine Learning m'ont sensibilisé à la qualité des données, à la rigueur expérimentale et à la maintenabilité du code.

J'approfondis actuellement l'AI Engineering, le RAG, les systèmes agentiques et les pratiques LLMOps/MLOps.

## Projets sélectionnés

### 01 · Job Market Intelligence — Data Engineering & LLM Engineering

*Projet personnel, 2026 · Python, Ollama, Qwen3 14B, MongoDB, ADLS Gen2, Databricks, SQL, Power BI*

Pipeline d'analyse du marché de l'emploi Data & IA en Île-de-France (collecte initiale : avril 2026). Transformation de données textuelles en données structurées et exploitables à l'aide d'un LLM local, puis modélisation dimensionnelle dans une architecture médaillon.

| Indicateur | Résultat |
|---|---:|
| Offres collectées | 2 472 |
| Offres après nettoyage et déduplication | 1 970 |
| Classification du métier — macro-F1 | 89,9 % |
| Classification de la séniorité — macro-F1 | 86,5 % |
| Normalisation des entreprises — accuracy | 100 % (35 noms) |

Évaluation LLM sur 39 offres de test pour les tâches de classification et d'extraction. Les résultats restent exploratoires : échantillon limité et sélection de prompts à distinguer d'une évaluation finale indépendante.

<p align="center"><a href="https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/images/pipeline_illustration.png"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/docs/images/pipeline_illustration.png" width="850" alt="Architecture du pipeline Job Market Intelligence"></a></p>

<p align="center"><a href="https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/src/transformation/evaluation_llm/assets/job_results.png"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/job_results.png" width="400" alt="Évaluation des versions de prompts pour la classification du métier"></a> <a href="https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/src/transformation/evaluation_llm/assets/seniortity_results.png"><img src="https://raw.githubusercontent.com/sebastiannati/Job-Market-Intelligence/main/src/transformation/evaluation_llm/assets/seniortity_results.png" width="400" alt="Évaluation de la classification de la séniorité"></a></p>

**Points techniques :** sorties structurées, versionnement et comparaison des prompts, analyse des erreurs, normalisation Regex/NER/LLM, stockage Parquet, modèle en étoile. L'automatisation complète reste un objectif ; le README du projet décrit l'intégration Azure SQL et Power BI comme en cours.

[Projet](https://github.com/sebastiannati/Job-Market-Intelligence) · [LLMExtractor](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/src/transformation/llm.py) · [Évaluation](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/llm_evaluation.md) · [Architecture](https://github.com/sebastiannati/Job-Market-Intelligence/blob/main/docs/architecture.md)

---

### 02 · Détection de la somnolence au volant — Capgemini

*Projet industriel, Polytech Sorbonne · OpenCV, MediaPipe, scikit-learn, tsfresh, HMM, LDA*

Reprise d'un pipeline de classification de la somnolence à partir de signaux faciaux. Identification d'une fuite de données entre instances d'une même vidéo, correction du protocole de validation et amélioration de la représentation temporelle des signaux.

| Validation croisée | F1 weighted |
|---|---:|
| StratifiedKFold (split par instance, biaisé) | 0,556 ± 0,059 |
| StratifiedGroupKFold (split par vidéo) | 0,439 ± 0,036 |

Cette comparaison illustre l'importance d'une évaluation rigoureuse, plutôt que la recherche d'un score artificiellement élevé. Le regroupement par vidéo ne garantit pas à lui seul une séparation par sujet.

<p align="center"><a href="https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/graphics/hmm_states_kss8-9_F_rldd_12-10.png"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/hmm_states_kss8-9_F_rldd_12-10.png" width="760" alt="États de fermeture des yeux identifiés par HMM"></a></p>
<p align="center"><a href="https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/graphics/lda_projection.png"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/lda_projection.png" width="400" alt="Analyse de séparabilité des classes par LDA"></a> <a href="https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/graphics/confusion_matrix_normalized_best_model.png"><img src="https://raw.githubusercontent.com/sebastiannati/Projet-Industriel-Capgemini/HEAD/graphics/confusion_matrix_normalized_best_model.png" width="350" alt="Matrice de confusion du modèle amélioré"></a></p>

**Points techniques :** feature engineering avec tsfresh, HMM gaussien à dix états, indicateurs PERCLOS et clignements, sélection statistique, Random Forest, optimisation d'hyperparamètres et analyse des erreurs. Démonstrateur à corriger selon le README du dépôt.

[Projet](https://github.com/sebastiannati/Projet-Industriel-Capgemini) · [Notebook d'amélioration](https://github.com/sebastiannati/Projet-Industriel-Capgemini/blob/HEAD/train_RF_enhanced.ipynb) · [Graphiques](https://github.com/sebastiannati/Projet-Industriel-Capgemini/tree/HEAD/graphics)

---

### 03 · ECG Denoising — Deep Learning & traitement du signal

*Projet, 2025 · PyTorch, NumPy, réseaux convolutifs 1D*

Conception d'un autoencodeur convolutif pour débruiter des signaux ECG à 12 dérivations. Simulation de plusieurs perturbations (interférences secteur, dérive de ligne de base, artefacts musculaires et de mouvement), entraînement et comparaison de configurations de modèles à l'aide de courbes de loss et de SNR.

**Points techniques :** architecture encodeur/décodeur paramétrable, Conv1d, pooling, upsampling, recherche d'hyperparamètres et analyse expérimentale. Projet d'expérimentation, non destiné à un usage clinique.

[Projet](https://github.com/sebastiannati/ECG_Denoising) · [Modèle PyTorch](https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/DAE.py) · [Simulation du bruit](https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/noise.py) · [Signal débruité (PDF)](https://github.com/sebastiannati/ECG_Denoising/blob/HEAD/src/results/100/clear_denoisy_test.pdf) · [Résultats des expérimentations](https://github.com/sebastiannati/ECG_Denoising/tree/HEAD/src/results/100)

---

### 04 · Applied Machine Learning — Instituto Superior Técnico

*Projets académiques en groupe · Séries temporelles, classification et segmentation*

- Identification de systèmes à l'aide de modèles ARX et de régression.
- Classification d'images : déséquilibre de classes, rééchantillonnage, Random Forest et réseaux neuronaux.
- Segmentation d'images par U-Net et comparaison d'approches par patchs.

<p align="center"><a href="https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part%201/predicted_vs_true_matrix.png"><img src="https://raw.githubusercontent.com/Seb65789/Lisboa-Machine-Learning-Project/HEAD/Part%201/predicted_vs_true_matrix.png" width="600" alt="Comparaison des valeurs prédites et réelles"></a></p>

[Projet](https://github.com/Seb65789/Lisboa-Machine-Learning-Project) · [Notebook ARX](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part%201/ARX_model.ipynb) · [Notebook segmentation](https://github.com/Seb65789/Lisboa-Machine-Learning-Project/blob/HEAD/Part_2/Classification_Problem_2/Classification_PB_2.ipynb)

### 05 · Deep Learning from scratch — Instituto Superior Técnico

Implémentation de perceptrons, de régressions logistiques et de MLP à partir de leurs fondements mathématiques, puis expérimentations avec PyTorch : optimisation, régularisation et courbes d'apprentissage.

[Projet](https://github.com/Seb65789/Lisboa_Deep_Learning) · [MLP from scratch](https://github.com/Seb65789/Lisboa_Deep_Learning/blob/HEAD/Homework/Homework_1/src/mlp_scratch.py) · [Résultats](https://github.com/Seb65789/Lisboa_Deep_Learning/tree/HEAD/Homework/Homework_1/results)

### 06 · OlympiFit Challenge — Software Engineering

Projet de développement d'un jeu vidéo en C++/SFML illustrant la programmation orientée objet et la structuration d'une application interactive.

[Projet](https://github.com/Seb65789/Olympifit-Challenge)

## Expérience professionnelle

**Data&Data — Data Analyst / Data Engineer | 09/2025 – 03/2026**

- Maintenance et amélioration de trois tableaux de bord Power BI ; contrôles qualité SQL sur Azure SQL ; suivi mensuel de plus de 300 000 références issues de plus de 500 sites pour plus de 30 clients.
- Refonte d'un outil de collecte Python : migration Selenium vers Playwright, programmation orientée objet, tests, documentation et versionnement Git.
- Logs, benchmarks automatisés et comparaison des deux scrapers sur un même échantillon par tests statistiques appariés. Taux de données manquantes réduit de 18 % à 4 %, temps d'extraction réduit de 10 %.

**LIP6 — Recherche** : étude des interactions entre intelligence artificielle et blockchain dans le cadre du projet LightChain ; synthèse bibliographique et rédaction scientifique.

## Compétences techniques

| Domaine | Technologies et méthodes |
|---|---|
| Mathématiques appliquées | Probabilités, statistiques, optimisation, analyse numérique, traitement du signal |
| Data Science | NumPy, Pandas, scikit-learn, Random Forest, SVM, HMM, LDA, PCA |
| Deep Learning | PyTorch, CNN, autoencodeurs, MLP, Computer Vision |
| IA générative | Ollama, Qwen3, extraction structurée, évaluation et versionnement des prompts |
| Data Engineering | Python, SQL, Playwright, MongoDB, ADLS Gen2, Databricks, Azure SQL, Parquet |
| Software Engineering | Python, C/C++, Git, Linux, POO, tests, documentation |
| Business Intelligence | Power BI, modélisation dimensionnelle |

## Formation

**Polytech Sorbonne** — Diplôme d'ingénieur, Mathématiques appliquées et informatique numérique (MAIN).

**Instituto Superior Técnico, Lisbonne** — Échange Erasmus, spécialisation Data Science et IA : Machine Learning, Deep Learning, mathématiques financières.

**Microsoft Certified: Azure Data Fundamentals** · **TOEIC 905/990**

## En cours d'approfondissement

RAG · APIs de modèles de langage · Systèmes agentiques · Tool calling · Évaluation et observabilité · MLOps/LLMOps

---

*Les projets académiques historiques sont également disponibles sur mon [second compte GitHub](https://github.com/Seb65789).* 
