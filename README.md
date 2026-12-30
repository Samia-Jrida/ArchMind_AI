<div align="center">

# 🧠 ArchMind AI

**Agent intelligent d'aide à la conception d'architecture logicielle**

*De la description d'un projet en langage naturel à une architecture justifiée, avec diagrammes et rapport.*

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Qwen%20·%20Ollama-000000?logo=ollama&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-tracking-0194E2?logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Tests](https://img.shields.io/badge/tests-234%20passed-22c55e)

<img src="docs/images/architecture.svg" alt="Architecture d'ArchMind AI" width="100%"/>

</div>

## 👥 Équipe

| | Membre | Rôle dans le projet |
|:---:|---|---|
| 🔵 | **Membre 1 — Wissal Halimi** | Analyse des besoins par LLM (Qwen · Ollama), garde-fous anti-hallucination, datasets et classifieur ML d'exigences |
| 🟣 | **Membre 2 — Samia Jrida** | Contrat de données (Pydantic), moteur d'architecture (règles, styles, composants, technologies), catalogue contrôlé, MLOps (MLflow, wheel, Docker, CI) |
| 🩷 | **Membre 3 — Hajar Nabaoui** | Comparaison des solutions et validation, générateurs C4 / UML / rapport, interface Streamlit |

**Encadrant :** M. Larhlimi Abderrahim

## ✨ Fonctionnalités

À partir d'une description de projet en langage naturel, ArchMind AI :

1. **extrait les besoins** fonctionnels, non fonctionnels et les contraintes avec un LLM local (Qwen via Ollama), protégé par des garde-fous anti-hallucination, et pose des **questions de clarification** si la description est incomplète ;
2. **fait vérifier chaque besoin** par un classifieur de Machine Learning entraîné sur des exigences réelles annotées (PROMISE, Promise+) ;
3. **propose un style architectural** (monolithe, modular monolith, microservices) par règles pondérées, et choisit les composants et les technologies dans un catalogue contrôlé ;
4. **compare les solutions** selon des critères pondérés (coût, complexité, scalabilité, maintenabilité, disponibilité) et vérifie la cohérence du modèle ;
5. **estime l'effort** de développement (modèle de régression entraîné sur 787 projets réels) ;
6. **génère les diagrammes** C4 Container, UML Component et UML Sequence (Mermaid), puis un **rapport Markdown** complet.

## 📊 Résultats du Machine Learning

| Modèle (Promise+, CV 10 folds) | Accuracy | F1 macro | F1 pondéré |
|---|:---:|:---:|:---:|
| Régression logistique | 75,2 % | 62,6 % | 76,3 % |
| Random Forest | 76,6 % | 61,3 % | 76,2 % |
| **SVM linéaire (déployé)** | **81,7 %** | **66,5 %** | **81,6 %** |

En français : **90 %** pour fonctionnel / non fonctionnel, **72 %** sur 5 catégories, **42 %** sur 12 classes (validation croisée 5 folds).

## 🚀 Démarrage rapide

**Avec Docker** (application + LLM, sans installer Python) :
```bash
docker compose up --build
```
Puis ouvrir http://localhost:8501.

**En local** (Python 3.11 et [Ollama](https://ollama.com) installés) :
```bash
python -m venv .venv
# Windows : .venv\Scripts\activate      Linux / Mac : source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env                  # Linux / Mac : cp .env.example .env
ollama pull qwen3:1.7b                  # ou qwen3-vl:4b-instruct (à indiquer dans .env)
streamlit run app.py
pytest                                  # tests automatisés
```

Les modèles ML entraînés sont fournis dans `models/`. Si l'onglet « Modèle ML » indique que le modèle est
indisponible (version de scikit-learn différente), réentraînez-le (environ 1 minute) :
```bash
python -m src.ml.train --skip-baseline
```

> **Important** : lancez toujours l'application et les tests avec le Python du `.venv`
> (`.venv\Scripts\python.exe`), pas le Python système — les versions de scikit-learn
> doivent correspondre à celles des modèles picklés.

## 🛠️ Stack technique

| Domaine | Outils |
|---|---|
| Interface | Streamlit (thème personnalisé, modes client / dev) |
| LLM | Qwen3 via Ollama (local, aucune donnée envoyée sur Internet) |
| Machine Learning | scikit-learn : TF-IDF + SVM linéaire, Random Forest, Ridge |
| Données | Pydantic (contrat de données), PROMISE / Promise+, datasets d'effort |
| Diagrammes | Mermaid (C4, UML), rendu SVG via Kroki |
| MLOps | MLflow, wheel Python, Docker / Compose, GitHub Actions |

---

# 📚 Documentation technique

## Estimation de l'effort

Un second modèle ML, de **régression**, estime l'effort de développement en heures-personnes. Il est entraîné
sur des projets réels du dépôt PROMISE (China, Desharnais, Maxwell, Kitchenham) :

```powershell
.venv\Scripts\python.exe -m src.ml.train_effort   # entraîne et évalue -> models/, reports/ml/effort_report.md
```

Les besoins extraits sont convertis en points de fonction, puis le modèle renvoie une fourchette
(onglet Architecture et rapport). Détails et limites : `docs/ml_dataset.md`.

## Suivi d'expériences MLflow (optionnel)

Si `mlflow` est installé, les scripts d'entraînement enregistrent automatiquement leurs runs dans
`mlflow.db` (SQLite local, aucun serveur requis) :

```bash
pip install mlflow          # optionnel — tout fonctionne sans
python -m src.ml.train            # run « classifier_exigences »
python -m src.ml.train_effort     # runs « effort_detailed_fp » et « effort_size_multisource »
mlflow ui                         # comparaison visuelle des expériences
```

Le tracking URI est fixé dans `src/ml/tracking.py` (`sqlite:///<projet>/mlflow.db`). Pour ouvrir
l'interface sur cette base depuis la racine du projet :

```powershell
python -m mlflow ui --backend-store-uri "sqlite:///$PWD/mlflow.db"
```

(`python -m mlflow` est utilisé plutôt que `mlflow ui` car Windows peut bloquer
l'exécutable `mlflow.exe` fraîchement installé — Smart App Control.)

Pour désactiver : `ARCHMIND_MLFLOW=0` dans `.env`. Le module `src/ml/tracking.py` est un no-op
silencieux si mlflow est absent ou en cas d'erreur — il ne peut pas faire échouer un entraînement.

## Distribution en package (wheel, optionnel)

Le projet peut être construit en wheel pour distribuer les modules Python comme bibliothèque :

```bash
pip install build
python -m build          # produit dist/archmind_ai-*.whl (et .tar.gz)
```

`pyproject.toml` déclare les dépendances et l'extra `mlflow` (`pip install archmind-ai[mlflow]`).
Note : le wheel contient le code ; les données (`data/`), modèles (`models/`) et le catalogue
(`src/catalog/*.json`) restent des assets du répertoire projet — voir `config/settings.py`.

## Docker

L'application et le LLM local se lancent ensemble, sans installer Python :

```bash
docker compose up --build            # 1er lancement : télécharge le modèle Ollama (plusieurs minutes)
```

Puis ouvrir http://localhost:8501. Le modèle et le mode d'affichage se choisissent dans un fichier `.env`
placé à côté de `docker-compose.yml` :

```
LLM_MODEL=qwen3-vl:4b-instruct
ARCHMIND_MODE=dev
```

| Commande | Rôle |
|---|---|
| `docker compose up --build` | Application (port 8501) + Ollama (port 11434) ; le modèle est téléchargé une seule fois (volume `ollama_data`) |
| `docker compose --profile train run --rm train` | Réentraîne le classifieur et l'estimateur d'effort, runs enregistrés dans `mlflow.db` |
| `docker compose --profile mlflow up mlflow` | Interface MLflow sur http://localhost:5000 |
| `docker compose down` | Arrête tout (les modèles Ollama téléchargés sont conservés) |

Ollama déjà installé sur la machine ? Lancer seulement l'image de l'application en la pointant vers l'hôte :

```bash
docker build -t archmind-ai .
docker run -p 8501:8501 -e OLLAMA_HOST=http://host.docker.internal:11434 \
           -e LLM_MODEL=qwen3-vl:4b-instruct archmind-ai
```

L'image (`Dockerfile`) part de `python:3.11-slim`, tourne avec un utilisateur sans privilèges et expose
un contrôle de santé (`/_stcore/health`). Les tests, `.env`, `.venv`, `.cache`, `mlruns` et `mlflow.db`
n'y entrent jamais (`.dockerignore`).

## Intégration continue (GitHub Actions)

`.github/workflows/ci.yml` s'exécute à chaque push et pull request :

| Job | Vérifie |
|---|---|
| **Tests** (Python 3.11 et 3.12) | Les modèles livrés se chargent, puis toute la suite `pytest` (les tests qui demandent Ollama sont ignorés) |
| **Entraînement ML + MLflow** | Réentraîne les deux modèles, contrôle que les runs MLflow existent et que les scores restent au niveau attendu (F/NF ≥ 0,85, R² effort ≥ 0,20) ; publie `mlflow.db` et les métriques |
| **Paquet (wheel)** | Construit le wheel et l'installe dans un environnement vierge |
| **Image Docker** | Valide `docker-compose.yml`, construit l'image, démarre le conteneur et attend la réponse de `/_stcore/health` |

Le résultat s'affiche dans l'onglet **Actions** du dépôt GitHub, et à côté de chaque commit (✓ ou ✗).

## Modes d'affichage de l'interface

L'interface a deux modes, choisis par la variable `ARCHMIND_MODE` du fichier `.env` :

- `client` (par défaut) : la version livrée au client, sans détail technique (nom du modèle,
  onglet ML, code Mermaid, temps de calcul, points de fonction) ;
- `dev` : la version complète, pour l'équipe et la soutenance.

Le thème de l'interface est défini dans `.streamlit/config.toml`.

## Diagrammes de séquence

Le pipeline propose trois niveaux de génération, par ordre de priorité :

1. **Scénarios décrits dans la demande** : si la description détaille des scénarios
   (« Scénario 1 : passer une commande… »), le LLM les structure
   (`src/services/scenario_extractor.py`) et le générateur les rend fidèlement —
   acteurs humains (`actor Client`, `actor Livreur`…), messages sur les vrais
   composants du modèle (résolution par synonymes FR/EN), fragments `alt`/`opt`/`else`/`end`.
2. **Chemins d'interactions réels** : les plus longues chaînes de relations du
   graphe de composants (frontend → backend → db…).
3. **Scénarios par besoin** : un diagramme centré sur chaque besoin couvert.

Le nombre de diagrammes est détecté dans la description (« deux diagrammes UML de
séquence », « 3 séquences »…) ou déduit du nombre de scénarios trouvés (défaut : 1,
maximum : 10). Sans scénario décrit ni LLM disponible, les diagrammes génériques
sont produits — l'application reste fonctionnelle.

Le diagramme **C4 Container** représente uniquement les données réelles du modèle :
frontière « système logiciel » nommée d'après le projet, stéréotypes `«conteneur»`,
`«composant»` (modules métier nichés dans le backend) et `«système externe»`,
relations réelles libellées (type + protocole), flèches pointillées pour
l'asynchrone — aucune relation inventée.

## Module de Machine Learning
| Commande | Rôle |
|---|---|
| `python -m src.ml.prepare_data` | `data/raw` → `data/processed` (parsing, harmonisation des classes, dédoublonnage) |
| `python -m src.ml.train` | comparaison des modèles (CV 10 folds) + entraînement du modèle déployé → `models/`, `reports/ml/` |
| `python -m src.ml.classifier "Le système doit répondre en moins de 2 secondes"` | classer une ou plusieurs exigences |

Résultats (détails : `reports/ml/rapport_entrainement.md`, dataset : `docs/ml_dataset.md`) :

| Évaluation | Fonctionnel / non fonctionnel | 5 catégories projet | 12 classes |
|---|---|---|---|
| Anglais, Promise+, SVM linéaire, CV 10 folds | 0,888 | – | 0,817 |
| Français, validation croisée 5 folds | 0,902 | 0,721 | 0,418 |
| Français, test strict (122 exigences jamais vues) | 0,893 | 0,664 | 0,352 |

## Structure
```
app.py                      interface Streamlit
src/pipeline.py             orchestration : analyze -> design -> render
src/services/               analyse des besoins par LLM (Membre 1)
                             + scenario_extractor.py (scénarios de séquence)
src/ml/                     classification ML des exigences + estimation d'effort
src/core/                   contrat de données (schemas.py, enums.py)
src/engine/architecture/    choix du style, composants, technologies (Membre 2)
src/engine/evaluation/      comparaison et validation (Membre 3)
src/generators/             diagrammes Mermaid et rapport
src/catalog/                catalogue contrôlé (styles, composants, technologies)
data/                       jeux de données (bruts, prétraités, français)
models/                     modèles entraînés + métriques
reports/ml/                 rapport d'entraînement, matrices de confusion
tests/                      tests automatisés (pytest)
Dockerfile, docker-compose.yml, .dockerignore   conteneurisation (app + Ollama + MLflow)
.github/workflows/ci.yml    intégration continue (tests, ML/MLflow, wheel, Docker)
pyproject.toml              paquet Python (wheel)
```
