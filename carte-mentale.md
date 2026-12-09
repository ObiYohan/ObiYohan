# Carte mentale : Johan Auneau, AI Engineer

```mermaid
mindmap
  root((Johan Auneau<br/>AI Engineer))
    Projets
      Formation OpenClassrooms
        Seattle : prédiction énergie, R² 0,63
        Home Credit : scoring crédit, coût métier
        IRM cérébrales : semi-supervisé, AUC 0,95
        LunarLander : agent RL PPO, score 267
        Coach d'échecs : agent RAG LangGraph
        Triage médical : LLM LoRA + DPO
      Projet personnel
        Puls-Events : chatbot RAG industrialisé
      Expérience pro : Senior Data Engineer
    Compétences
      Frameworks IA
        Python ★★★★☆
        scikit-learn ★★★☆☆
        PyTorch ★★☆☆☆
        Hugging Face ★★★★☆
        LangGraph ★★☆☆☆
        TensorFlow ★☆☆☆☆
      LLM et RAG
        RAG FAISS et Milvus ★★★☆☆
        Fine-tuning LoRA DPO ★★★☆☆
        Azure OpenAI ★★☆☆☆
      MLOps
        MLflow ★★★★☆
        DVC ★★☆☆☆
        GitHub Actions ★★★★☆
        Evidently ★★★☆☆
        Airflow ★★★★★
      Cloud
        GCP ★★★★★
        Azure Container Apps ★★★☆☆
        Vertex AI, SageMaker ★☆☆☆☆
      Conteneurs
        Docker Compose ★★★★☆
        Kubernetes ★★★☆☆
      Langues
        Français : natif
        Anglais : B1
    Réflexivité
      Avec du recul
        Garder l'usage final en tête : ce que les métriques veulent dire compte plus que leur valeur
        Versionner données et modèles dès le départ
      Progrès constatés
        Du notebook au service en production
      À approfondir
        Évaluation et monitoring des LLM
        IA de confiance et AI Act
      Vision du métier
        Avant : entraîner le meilleur modèle
        Aujourd'hui : livrer un système fiable, mesuré et sobre en coûts
    Soft skills
      Esprit d'analyse
      Curiosité et apprentissage continu
      Vulgarisation
      Autonomie et adaptation
      Créativité
      Rigueur et éthique
```

## 1. Projets et preuves

| Projet | Type | Ce que ça démontre | Résultat clé | Livrable |
|---|---|---|---|---|
| Puls-Events LLMOps | **Projet personnel** | RAG FAISS, CI hebdomadaire, DVC, MLflow, Evidently, Azure, 238 tests | API en ligne sur Azure | [Dépôt](https://github.com/ObiYohan/puls-events-llmops) |
| Prédiction énergie Seattle | Formation | ML supervisé, feature engineering, Optuna, détection de fuite | R² ≈ 0,63 (test) | [Dépôt](https://github.com/ObiYohan/seattle-building-energy-prediction) |
| Home Credit : risque de défaut | Formation | Classification déséquilibrée, métrique métier, SHAP, MLflow | Seuil optimisé (FN = 10 × FP) | [Dépôt](https://github.com/ObiYohan/home-credit-default-risk) |
| IRM cérébrales semi-supervisé | Formation | Embeddings PyTorch, self-training, label spreading | AUC 0,95 avec 50 labels | [Dépôt](https://github.com/ObiYohan/brain-mri-semi-supervised-classification) |
| Agent RL LunarLander | Formation | Gymnasium, DQN maison, PPO, domain randomization, FastAPI + Gradio | Score 267 (seuil 200) | [Dépôt](https://github.com/ObiYohan/RL-Agent-LunarLander) |
| Coach d'ouvertures d'échecs | Formation | Agent LangGraph, RAG Milvus, Stockfish, Angular, 7 services Docker | Démo complète en local | [Dépôt](https://github.com/ObiYohan/AI_agent_for_learning_chess_openings) |
| Triage médical | Formation | Fine-tuning Qwen3 LoRA + DPO, données bilingues, licences, API | Score QCM doublé | [Dépôt](https://github.com/ObiYohan/AI_agent_for_medical_triage) · [Modèle Hugging Face](https://huggingface.co/0biyohan/qwen3-1.7b-medical-triage-fr) |
| Senior Data Engineer | Expérience pro | Airflow, GCP, Kubernetes, SQL, pipelines de données | | [Profil LinkedIn](https://www.linkedin.com/in/johan-auneau-60808b276) |

## 2. Compétences et niveaux

Échelle : 1 = notions, 2 = utilisé une fois, 3 = utilisé en projet, 4 = autonome sur plusieurs projets, 5 = maîtrise / pro.

| Catégorie | Compétence | Niveau | Preuve |
|---|---|---|---|
| Frameworks IA | Python | ▰▰▰▰▱ 4/5 | Tous les projets, expérience pro |
| | Hugging Face (Transformers, PEFT, TRL) | ▰▰▰▰▱ 4/5 | Triage : modèle et dataset publiés |
| | scikit-learn, XGBoost, LightGBM | ▰▰▰▱▱ 3/5 | Seattle, Home Credit, IRM |
| | PyTorch | ▰▰▱▱▱ 2/5 | DQN maison, embeddings IRM |
| | LangGraph | ▰▰▱▱▱ 2/5 | Coach d'échecs |
| | TensorFlow, spaCy | ▰▱▱▱▱ 1/5 | Non pratiqués |
| LLM et RAG | RAG (FAISS, Milvus) | ▰▰▰▱▱ 3/5 | Puls-Events, échecs |
| | Fine-tuning LoRA + DPO | ▰▰▰▱▱ 3/5 | Triage médical |
| | Azure OpenAI | ▰▰▱▱▱ 2/5 | Puls-Events |
| MLOps | Airflow | ▰▰▰▰▰ 5/5 | Expérience pro |
| | MLflow | ▰▰▰▰▱ 4/5 | Home Credit, triage, Puls-Events |
| | GitHub Actions | ▰▰▰▰▱ 4/5 | Puls-Events (pipeline hebdomadaire) |
| | Evidently | ▰▰▰▱▱ 3/5 | Puls-Events (dérive) |
| | DVC | ▰▰▱▱▱ 2/5 | Puls-Events |
| Cloud IA | GCP | ▰▰▰▰▰ 5/5 | Expérience pro |
| | Azure (Container Apps) | ▰▰▰▱▱ 3/5 | Puls-Events |
| | Vertex AI, SageMaker | ▰▱▱▱▱ 1/5 | |
| Conteneurs | Docker, Docker Compose | ▰▰▰▰▱ 4/5 | Échecs (7 services), Puls-Events |
| | Kubernetes | ▰▰▰▱▱ 3/5 | Expérience pro |
| Langues | Français | Natif | |
| | Anglais | B1 | Fiches LinkedIn bilingues, sources en anglais |

## 3. Réflexivité

**Ce que je ferais autrement**
- Ne pas perdre de vue l'usage final : être moins focalisé sur la valeur des métriques que sur ce qu'elles veulent dire (sur Home Credit, un faux négatif coûte 10 fois plus qu'un faux positif ; sur l'IRM, 50 images de test donnent seulement une tendance).
- Versionner données et modèles dès le premier jour, plutôt qu'au moment d'industrialiser (DVC n'arrive qu'avec Puls-Events).
- Choisir les services de démo en pensant à leur durée de vie : l'API Mistral gratuite et les Spaces Docker gratuits ont disparu en cours de route.

**Progrès que je constate**
- Je suis passé du notebook au service : API FastAPI, Docker, CI, monitoring, tests automatisés.
- Je sais maintenant adapter un LLM (LoRA, DPO) et pas seulement l'appeler.

**Ce que je veux approfondir**
- L'évaluation et la surveillance des LLM en production (LLM-as-judge, RAGAS, dérive).
- L'IA de confiance : biais, sécurité, conformité à l'AI Act.
- Un cloud IA managé (Vertex AI, cohérent avec mon expérience GCP).

**Ce que la formation m'a apporté et ma vision du métier**
- Avant : je voyais l'AI Engineer comme quelqu'un qui entraîne le meilleur modèle.
- Aujourd'hui : c'est quelqu'un qui livre un **système** fiable, mesuré, sobre en coûts et surveillé. Le modèle n'est qu'une brique, et mon expérience de Data Engineer (pipelines, qualité des données) en est une base solide.

**Bilan**
- 3 compétences clés acquises : industrialisation LLMOps, fine-tuning de LLM, RAG et agents.
- 2 axes de progression : évaluation et monitoring des LLM, IA de confiance et AI Act.

## 4. Soft skills (chacune avec une preuve)

| Soft skill | Exemple concret |
|---|---|
| Esprit d'analyse et résolution de problèmes | Seuil de décision optimisé sur un coût métier (Home Credit), détection de fuite de données (Seattle) |
| Curiosité et apprentissage continu | Du Q-learning sur FrozenLake à un PPO avec domain randomization ; modèles Qwen3 récents |
| Communication et vulgarisation | README détaillés en français, limites assumées, fiches LinkedIn bilingues, dashboards Gradio |
| Autonomie et adaptation | Migration de Puls-Events vers Azure quand l'API Mistral gratuite a fermé, avec un budget de 100 $ |
| Créativité | Coach d'échecs qui combine Stockfish, RAG et vidéos YouTube |
| Rigueur et éthique | Licences des données citées, avertissement « sans validation médicale » sur le triage |
