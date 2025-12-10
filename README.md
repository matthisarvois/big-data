# Pipeline ETL Big Data - SNCF GCP

Pipeline ETL pour l'analyse des données de transport en commun d'Île-de-France sur Google Cloud Platform.

## Structure du Projet

```
m2-univ-reims-sep-cs-etl-sncf-gcp/
├── notebooks/
│   ├── 0_test_connection.ipynb          # Test de connexion GCS/BigQuery
│   ├── 1_[EXTRACT]_ingest_to_gcs.ipynb    # Extraction et ingestion vers GCS (bronze)
│   ├── 2_[LOAD]_load_to_bigquery.ipynb    # Chargement vers BigQuery (silver)
│   └── 3_[TRANSFORM]_analyze_for_gold.ipynb  # Analyse pour la couche gold
├── src/
│   ├── gcs_utils.py                       # Utilitaires GCS
│   └── bq_utils.py                        # Utilitaires BigQuery
├── data/                                  # Données locales (temporaires)
├── secrets/                               # Credentials GCP
└── pyproject.toml                          # Dépendances gérées via uv
```

## Architecture du Pipeline

Le pipeline suit une architecture en **3 couches** (Medallion Architecture) :

1. **Bronze** (GCS) : Données brutes, non transformées  
2. **Silver** (BigQuery) : Données nettoyées et schématisées  
3. **Gold** (BigQuery) : Données enrichies et prêtes pour l'analyse métier  

---

## Liens vers les Sources de Données

### Île-de-France Mobilités
- Portail Open Data : https://data.iledefrance-mobilites.fr/
- API Documentation : https://data.iledefrance-mobilites.fr/api/explore/v2.1/catalog/
- Datasets utilisés :
  - Emplacement des gares  
  - Référentiel des lignes  
  - Arrêts  
  - Liste des transporteurs  
  - Validations historiques réseau ferré  

### Ministère de l'Éducation Nationale  
- Portail Open Data : https://data.education.gouv.fr/  
- Dataset : https://data.education.gouv.fr/explore/dataset/fr-en-calendrier-scolaire/

### API Calendrier Gouv  
- Documentation : https://calendrier.api.gouv.fr/  
- Endpoint Jours Fériés : https://calendrier.api.gouv.fr/jours-feries/

### Open-Meteo  
- Documentation : https://open-meteo.com/en/docs  
- API Historique : https://open-meteo.com/en/docs/historical-weather-api  

### GeoAPI  
- Documentation : https://geo.api.gouv.fr/  
- API Communes : https://geo.api.gouv.fr/communes  

---

# Démarrage Rapide

## Prérequis

1. Compte Google Cloud Platform avec un projet actif  
2. Service Account avec les permissions nécessaires  
3. Bucket GCS créé  
4. Python 3.11+  
5. uv installé (gestionnaire de dépendances)

---

# Installation (version uv)

```bash
# Cloner le repository
git clone https://gitlab-mi.univ-reims.fr/coll0155/big-data-sncf.git
cd big-data-sncf

# Installer uv si nécessaire
curl -LsSf https://astral.sh/uv/install.sh | sh

# Installer toutes les dépendances du projet
uv sync

# Ajouter un kernel Jupyter (recommandé pour les notebooks)
uv run python -m ipykernel install --user --name big-data-sncf --display-name "Python (big-data-sncf)"
```

---

## Configuration

Créer un fichier `.env` à la racine du projet contenant :

```env
PROJECT_ID=your-gcp-project-id
GOOGLE_APPLICATION_CREDENTIALS=secrets/your-service-account.json
BUCKET_NAME=your-gcs-bucket-name
```

Placer le fichier JSON dans `secrets/` (ne jamais le versionner).

---

## Exécution des Notebooks

Lancer Jupyter via uv :

```bash
uv run jupyter lab
```

Description des notebooks :

1. `0_test_connection.ipynb` – Vérification des connexions GCS et BigQuery  
2. `1_[EXTRACT]_ingest_to_gcs.ipynb` – Extraction via API et ingestion dans GCS (bronze)  
3. `2_[LOAD]_load_to_bigquery.ipynb` – Chargement vers BigQuery (silver)  
4. `3_[TRANSFORM]_analyze_for_gold.ipynb` – Transformation analytique (gold)  

---

## Documentation des Notebooks

- `0_test_connection.ipynb` : Vérifie l'environnement et les accès GCP  
- `1_[EXTRACT]_ingest_to_gcs.ipynb` : Extraction & ingestion dans GCS  
- `2_[LOAD]_load_to_bigquery.ipynb` : Structuration et chargement dans BigQuery  
- `3_[TRANSFORM]_analyze_for_gold.ipynb` : Analyses et préparation de la couche gold  

---

## Technologies Utilisées

- Google Cloud Storage  
- BigQuery  
- Google Cloud Python SDK  
- Pandas  
- uv  
- Jupyter  

---

## Licence

Projet pédagogique pour le Master M2 SEP et M2 CS de l’Université de Reims Champagne-Ardenne.

## Auteurs

Projet initial : Mohamed Ettouil  
Adaptation : Nicolas Collin
