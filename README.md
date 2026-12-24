# Projet de fin de formation – Data Fullstack

**Projet de fin de formation du Bootcamp Fullstack Data de Jedha :**

<<<<<<< HEAD
**Pour un propriétaire souhaitant entreprendre des travaux de rénovation énergétique, quel coût prévoir et quels gains économiques, quelles économies d’énergie, quelles réductions d’émissions de gaz à effet de serre et quelle amélioration de la classe DPE peut-on estimer après travaux ?**
=======
**Pour un propriétaire souhaitant entreprendre des travaux de rénovation énergétique, quel coût prévoir et quels gains économiques, quelles économies d’énergie, quelles réductions d’émissions de gaz à effet de serre et quelle amélioration de la classe DPE peut-on estimer après travaux ? **
>>>>>>> 873859f8ea646b2b0ada739124422c315475771b

**Équipe**  
Mehdi Mattar · Camille-Amélie Sand · Guillaume Stezycki 

## 1\. Contexte et objectif

À partir des audits énergétiques de l’ADEME, croisés avec les données socio-économiques de l’INSEE relatives au niveau de vie médian et au taux de pauvreté par commune en 2023, ce projet vise à analyser les enjeux de la rénovation énergétique à l’échelle nationale et à développer des modèles prédictifs permettant d’estimer, pour les particuliers, le coût des travaux, les économies d’énergie et financières, les émissions de gaz à effet de serre évitées ainsi que la classe DPE prévisionnelle après rénovation.

Il répond à deux objectifs complémentaires : accompagner les particuliers dans leurs projets de rénovation et identifier les territoires prioritaires au regard des enjeux énergétiques et sociaux.

## 2\. Architecture et flux de données

Le projet couvre l’ensemble du cycle de vie de la donnée, depuis l’extraction automatisée des audits énergétiques de l’ADEME au format parquet dans Google Cloud Storage (GCP), actualisés chaque semaine, jusqu’à leur exploitation analytique et leur restitution applicative. Les données socio-économiques de l’INSEE, statiques et correspondant à l’année 2023, sont intégrées directement dans GCP au format CSV. Les données sont ensuite nettoyées, transformées, fusionnées et structurées, reposant sur une architecture Bronze / Silver dans GCP. Elles sont ensuite chargées et matérialisées sous forme de 4 tables de dimensions et 1 table de fait dans MotherDuck, qui constitue la couche Gold du projet et centralise les données prêtes à l’analyse. MotherDuck alimente ainsi les requêtes SQL pour les analyses exploratoires dont les visualisations (dashboard) et les modèles de Machine Learning pour l'application Streamlit.

### Sources de données

ADEME - Audits énergétiques logement existants (depuis le 1 septembre 2023) : https://data.ademe.fr/datasets/audit-opendata?utm_source 

INSEE - Niveau de vie, taux de pauvreté, décomposition du revenu disponible en 2023 : https://catalogue-donnees.insee.fr/fr/catalogue/recherche/DS_FILOSOFI_CC 

### Stockage en « médaillon »

| Niveau | Où | Contenu |
|---|---|---|
| `Bronze` | GCS : bucket/data/bronze | Données extraites : df_Audit_extrait.parquet + DS_FILOSOFI_CC_2023_CSV_FR.zip |
| `Silver` | GCS : bucket/data/silver | Données nettoyées et fusionnées : df_Audit_INSEE_complet |
| `Gold` | MotherDuck | 5 tables : Fact_renovation + Dim_travaux + Dim_logement + Dim_deperdition + Dim_commune |

### Entrepôt MotherDuck

| Table | Contenu |
|---|---|
| `Fact_renovation` | Caractéristiques des travaux de rénovation, incluant leur coût, les économies d'énergie et financières générées ainsi que les émissions de GES évitées |
| `Dim_travaux` | Caractéristiques des travaux de rénovation, incluant leur nature et les types d'interventions réalisés |
| `Dim_logement` | Caractéristiques des logements, incluant leur type (maison, appartement ou immeuble) et leur surface |
| `Dim_deperdition` | Caractéristiques des déperditions thermiques des logements |
| `Dim_commune` | Caractéristiques des communes, incluant leurs revenus |

### Schéma global de l'architecture 

<p align="left">
  <img src="docs/architecture_pipeline.png" width="1200" alt="Architecture du pipeline ETL">
</p>

## 3\. Automatisation, qualité et monitoring du pipeline

L’automatisation du pipeline ETL est assurée par GitHub Actions à partir du workflow. Celui-ci orchestre l’exécution des scripts Python d’extraction, de transformation et de chargement, selon une planification hebdomadaire. Son exécution nécessite la configuration de secrets et variables d'environnement permettant de sécuriser les accès aux services externes (GCP et MotherDuck): une clé de compte de service Google Cloud (`GCP_SA_KEY`) et un jeton d'authentification MotherDuck (`MOTHERDUCK_TOKEN`) configurés dans les *Repository Secrets*, ainsi que le tarif mensuel du stockage GCP (`GCP_STORAGE_PRICE_USD_GIB_MONTH`) configurés dans les *Repository Variables*. 

Un dispositif de Data Quality, exécuté en amont du chargement dans MotherDuck, contrôle la conformité des données et bloque leur intégration en cas d’anomalie. Il génère un rapport au format JSON. En fin de pipeline, un système de monitoring assure le suivi des trois scripts Python (extraction, transformation et chargement), en enregistrant pour chacun la durée d’exécution, la consommation mémoire, les performances CPU et le statut d’exécution. Il intègre également une estimation du coût mensuel du stockage des données dans Google Cloud Storage. Ces informations sont consignées dans un rapport au format JSONL.

**Démonstration du pipeline en production :** [Voir la vidéo](docs/pipeline_en_production.mp4)

## 4\. Application et fonctionnalités

L’application s’articule autour de deux volets :

Le premier volet **\*app\*** propose un simulateur de rénovation énergétique destiné aux propriétaires de maisons individuelles. À partir des caractéristiques du logement (surface, classe DPE initiale et système de chauffage actuel) et des travaux envisagés, il mobilise les modèles de Machine Learning retenus pour estimer les économies d’énergie (kWh/an) et financières (€/an), les émissions de gaz à effet de serre évitées (kg CO₂e/an), le budget des travaux (€) ainsi que la classe DPE prévisionnelle après travaux. Les simulations portent sur différents types d’interventions : remplacement du système de chauffage, isolation des murs ou isolation de la toiture. Le coût annuel initial des cinq usages, issu de l’audit énergétique, peut être renseigné de manière facultative afin d’affiner les estimations. L’application permet également de comparer deux scénarios de travaux.

Le second volet **visualisations** (dashboard) propose une analyse exploratoire et territoriale du jeu de données dans sa globalité, au travers de visualisations et cartographies permettant d’étudier la répartition des passoires énergétiques, les potentiels d’économies et les disparités socio-économiques entre territoires. Une cartographie de l’indice de priorité, croisant le nombre de passoires énergétiques, le potentiel moyen d’économies et le niveau de vie médian, permet notamment d’identifier les communes présentant des enjeux importants en matière de rénovation énergétique.

### Lancement en ligne

L'application est accessible en ligne via le lien suivant : https://renovation-streamlit.onrender.com/

### Lancement local avec Docker

Les services Docker assurent l’exécution de Streamlit et de FastAPI.

Une fois le dépôt cloné, un fichier `.env` doit être créé à la racine du projet afin de permettre aux services Docker de se connecter à MotherDuck. Il contient le jeton d’authentification, qui ne doit pas être partagé ni versionné dans Git.

```dotenv
motherduck_token=VOTRE_JETON
```
Depuis la racine du dépôt, avec Docker démarré, le fichier Compose dans `streamlit/` et le modèle dans `ML/model.joblib` :

```powershell
cd streamlit
docker compose --env-file ../.env up --build
```

L'application Streamlit est alors accessible à l'adresse suivante : http://localhost:8501. 

## 5\. Structure du dépôt GitHub

```
Projet_renovation-energetique/
│
├── .github/workflows/
│   └── pipeline.yaml
│       # Orchestration et automatisation du pipeline ETL avec GitHub Actions
│
├── ML/
│   └── model.joblib
│       # Modèles de Machine Learning entraînés et sauvegardés, utilisés par l'API FastAPI
│
├── dev/                             # Notebooks de développement, exploration et analyse
│   ├── extract_audit.ipynb
│   │   # Extraction des données ADEME vers la couche Bronze dans GCP
│   │   # bucket-projet-rncp-renov-2026/data/bronze/df_Audit_extrait.parquet
│   │   # bucket-projet-rncp-renov-2026/data/cache/ : conservation des téléchargements mensuels pour permettre la reprise de l’extraction sans retélécharger les données déjà récupérées
│   │
│   ├── transform.ipynb
│   │   # Nettoyage, transformation et fusion des données ADEME et INSEE vers la couche Silver
│   │   # bucket-projet-rncp-renov-2026/data/silver/df_Audit_INSEE_complet.parquet
│   │
│   ├── load.ipynb
│   │   # Chargement et matérialisation des données Silver dans MotherDuck (couche Gold)
│   │   # renovations_rncp/renov_dimensions/
│   │   # Fact_renovation, Dim_commune, Dim_deperdition, Dim_logement, Dim_travaux
│   │
│   ├── fusion.ipynb
│   │   # Préparation et fusion des données nécessaires à l'application (visualisations et prédictions)
│   │
│   ├── visualisations.ipynb
│   │   # Analyse exploratoire et création des visualisations statistiques et cartographiques
│   │
│   └── ML.ipynb
│       # Entraînement, évaluation et sélection des modèles prédictifs
│
├── pipeline/                        # Scripts Python du pipeline ETL, des contrôles qualité et du monitoring
│   ├── extraction_audit.py
│   │   # Extraction automatisée des données ADEME vers la couche Bronze dans GCP
│   │   # bucket-projet-rncp-renov-2026/data/bronze/df_Audit_extrait.parquet
│   │
│   ├── transform.py
│   │   # Nettoyage, transformation et fusion des données ADEME et INSEE vers la couche Silver
│   │   # bucket-projet-rncp-renov-2026/data/silver/df_Audit_INSEE_complet.parquet
│   │
│   ├── load.py
│   │   # Chargement et matérialisation des données Silver dans MotherDuck (couche Gold)
│   │   # renovations_rncp/renov_dimensions/
│   │   # Fact_renovation, Dim_commune, Dim_deperdition, Dim_logement, Dim_travaux
│   │
│   ├── monitoring.py
│   │   # Suivi des performances et du statut d'exécution des scripts ETL
│   │   # Génération d'un rapport de monitoring au format JSONL
│   │
│   ├── quality_checks.py
│   │   # Contrôle de la qualité des données avant chargement dans MotherDuck
│   │   # Génération d'un rapport JSON et blocage du chargement en cas d'anomalie
│   │
│   └── requirements-pipeline.txt
│       # Dépendances Python nécessaires à l'exécution du pipeline ETL
│
├── streamlit/                       # Application de simulation énergétique
│   ├── app/                         # Interface utilisateur Streamlit
│   │   ├── app.py
│   │   │   # Simulateur de rénovation énergétique : formulaire de saisie et affichage des prédictions
│   │   │
│   │   ├── requirements.txt
│   │   │   # Dépendances Python de l'interface Streamlit
│   │   │
│   │   ├── Dockerfile
│   │   │   # Configuration de l'image Docker de l'interface
│   │   │
│   │   └── pages/
│   │       └── visualisations.py
│   │           # Analyse exploratoire du jeu de données, visualisations et cartographies
│   │
│   ├── api/                         # API de prédiction FastAPI
│   │   ├── api.py
│   │   │   # Routes FastAPI pour les requêtes de prédiction et le chargement des modèles
│   │   │
│   │   ├── Dockerfile
│   │   │   # Configuration de l'image Docker de l'API
│   │   │
│   │   └── requirements.txt
│   │       # Dépendances Python de l'API FastAPI
│   │
│   ├── compose.yaml
│   │   # Configuration Docker Compose pour lancer Streamlit et FastAPI
│   │
│   ├── README.md
│   │   # Documentation de l'application et instructions d'exécution
│   │
│   └── fusion.py
│       # Préparation et fusion des données nécessaires aux visualisations et prédictions
│
├── .gitignore
│   # Fichiers et dossiers exclus du suivi Git
│
├── README.md
│    # Présentation générale du projet, architecture et instructions d'installation
│
└── docs/   
     ├── architecture_pipeline.png 
     │    # Schémé de l'architecture du pipeline
     └── pipeline_en_production.mp4
          # Vidéo de démonstration du pipeline en production
     
```

## 6\. Composants techniques

| Composant | Technologies et bibliothèques | Rôle |
|---|---|---|
| Orchestration | GitHub Actions | Automatisation et planification hebdomadaire du pipeline ETL |
| Extraction et transformation | Python, Pandas, NumPy | Extraction, nettoyage, traitement et fusion des données |
| Accès au stockage cloud | Google Cloud Storage, GCSFS | Stockage et accès aux fichiers dans le bucket GCP |
| Entrepôt de données | DuckDB, MotherDuck | Structuration des données en tables et exécution des requêtes SQL |
| Visualisation des données | Pandas, NumPy, Plotly | Analyses exploratoires et création de visualisations interactives |
| Machine Learning | Scikit-learn, Pandas, NumPy, Joblib | Entraînement, évaluation et sauvegarde des modèles de prédiction |
| Qualité des données | Pandas, NumPy, PyArrow | Contrôle et validation des données avant leur chargement dans MotherDuck |
| Monitoring | Psutil, GCSFS | Suivi des performances, des ressources utilisées et du stockage cloud |
| API | FastAPI, Pydantic, Joblib, Pandas | Chargement des modèles et mise à disposition des prédictions via une API |
| Interface utilisateur | Streamlit, Requests, Pandas | Développement du simulateur de rénovation énergétique et des visualisations exploratoires |
| Conteneurisation | Docker | Conteneurisation et lancement local de l'application et de l'API |
| Gestion de la configuration | python-dotenv | Chargement des variables d'environnement depuis le fichier `.env` en local |
| Conteneurisation | Docker | Déploiement local de l'application et de l'API |
