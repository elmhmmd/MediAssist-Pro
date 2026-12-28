# MediAssist Pro

Assistant RAG pour les techniciens de laboratoire. Il répond en français aux questions sur l'utilisation, l'entretien et le dépannage d'équipements biomédicaux, à partir d'un manuel technique PDF, en citant le chapitre et la section d'origine.

## Fonctionnement

1. **Extraction** : lecture du PDF avec pdfplumber, avec gestion des pages à deux colonnes et des tableaux.
2. **Chunking** : découpage par chapitre et section, puis en segments de 800 caractères (chevauchement de 150), avec métadonnées.
3. **Indexation** : embeddings `all-MiniLM-L6-v2` stockés dans ChromaDB.
4. **Recherche** : sélection MMR des 4 passages les plus pertinents et les moins redondants.
5. **Génération** : Mistral, via Ollama, répond uniquement à partir du contexte fourni.
6. **Suivi** : configuration, réponses et scores DeepEval (pertinence, fidélité) enregistrés dans MLflow.

## Stack

| Domaine | Technologies |
|---|---|
| RAG | LangChain, ChromaDB, Ollama |
| Back-end | FastAPI, SQLAlchemy, PostgreSQL, JWT |
| Interface | Streamlit |
| LLMOps et monitoring | MLflow, DeepEval, Prometheus, Grafana |
| DevOps | Docker Compose, Kubernetes, GitHub Actions |

## Démarrage

Prérequis : Docker et [Ollama](https://ollama.com) installé sur la machine hôte.

```bash
ollama pull mistral
```

Créer le fichier `.env` à partir du modèle, puis y renseigner `SECRET_KEY` :

```bash
cp .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"   # génère une clé
```

```bash
docker compose up --build
```

La base vectorielle est déjà incluse dans le dépôt.

| Service | URL |
|---|---|
| Interface | http://localhost:8501 |
| API (Swagger) | http://localhost:8000/docs |
| MLflow | http://localhost:5000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

## API

| Méthode | Route | Accès |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Public |
| GET | `/auth/me` | Connecté |
| POST | `/query/` | Connecté |
| GET | `/query/history` | Connecté |
| GET | `/admin/users`, `/admin/stats` | Admin |
| DELETE | `/admin/users/{id}` | Admin |
| GET | `/health`, `/metrics` | Public |

## Tests

Les tests utilisent SQLite et ne nécessitent ni PostgreSQL ni Ollama (Python 3.12) :

```bash
pip install -r requirements.lock
DATABASE_URL=sqlite:///./test.db SECRET_KEY=test python -m pytest tests/ -v
```

## CI/CD et Kubernetes

À chaque push, GitHub Actions lance les tests, publie l'image sur Docker Hub, puis valide les manifestes du dossier `k8s/` sur Minikube (`--dry-run=server`).

## Réindexer les documents

```bash
python rag/pdf_extractor.py data.pdf data.txt
python rag/indexer.py data.txt --source data.pdf
```

## Structure

```
app/                API FastAPI (routes, services, modèles, sécurité)
rag/                extraction, chunking, indexation, recherche, suivi MLflow
streamlit_app.py    interface utilisateur
k8s/                manifestes Kubernetes
grafana/            source de données et tableau de bord
tests/              tests de l'API et du pipeline RAG
```
