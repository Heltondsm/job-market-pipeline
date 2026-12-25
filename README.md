# 📡 Pipeline de veille du marché de l'emploi data

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Dépendances](https://img.shields.io/badge/dépendances-aucune-22c55e?style=flat-square)
![APIs](https://img.shields.io/badge/APIs-France_Travail_·_INSEE_Sirene-0f62fe?style=flat-square)
![Statut](https://img.shields.io/badge/Statut-en_production-22c55e?style=flat-square)

Pipeline qui collecte chaque semaine les offres d'emploi data et les entreprises du secteur, à partir de deux APIs publiques. Il déduplique, classe par famille de métiers, et écrit des fichiers exploitables. **Aucune dépendance externe, la bibliothèque standard suffit.**

---

## 📖 Contexte

Je suis en reconversion vers la data et je consultais cinq sites d'offres chaque semaine, en refaisant les mêmes recherches et en relisant les mêmes annonces. C'était long et je n'avais aucune vue d'ensemble : impossible de dire si le marché du Data Engineer bougeait plus que celui du Data Analyst, ni où étaient réellement les postes.

J'ai construit ce pipeline pour arrêter de chercher à la main et commencer à mesurer.

---

## 🎯 Ce qu'il fait

- Lance **14 recherches métier** sur l'API France Travail et fusionne les résultats
- **Déduplique** sur l'identifiant d'offre (une même annonce ressort sur plusieurs recherches)
- **Classe** chaque offre dans une famille de métiers à partir de son intitulé
- Détecte les **alternances**, qui ne sont pas toujours signalées par le champ prévu
- Récupère les **entreprises de 50 salariés et plus** sur trois codes NAF via l'INSEE Sirene
- Écrit le tout en **JSON et CSV**, et en `.js` si le résultat doit alimenter une page locale

---

## 🏗️ Architecture

```mermaid
flowchart LR
  A[API France Travail<br/>OAuth2] --> C[14 recherches]
  C --> D[Déduplication]
  D --> E[Classification]
  E --> G[(JSON / CSV / JS)]
  B[API INSEE Sirene] --> F[3 codes NAF<br/>fusion par entreprise]
  F --> G
```

| Module | Rôle |
|---|---|
| `src/config.py` | clés lues depuis `.env`, recherches et codes NAF |
| `src/http_client.py` | appels HTTP, relances avec attente croissante |
| `src/france_travail.py` | OAuth2, recherche, normalisation, classification |
| `src/sirene.py` | recherche d'entreprises, fusion, tri par effectif |
| `src/outputs.py` | écriture JSON, CSV et JS |
| `pipeline.py` | orchestration et rapport d'exécution |

---

## 🔍 Ce que ça donne

Relevé du 4 octobre 2026, sur l'ensemble de la France :

| | |
|---|---|
| Offres collectées | **787**, dont 38 en alternance |
| Entreprises | **1 135** de 50 salariés et plus, en Île-de-France |
| Durée | **14 secondes** |

Répartition par famille de métiers :

| DE | DA | BI | ML | DS | GOUV | AE | Autres data |
|---|---|---|---|---|---|---|---|
| 224 | 142 | 118 | 91 | 90 | 87 | 20 | 15 |

Une donnée que je n'aurais pas vue en cherchant à la main : les postes de Data Engineer sont **1,6 fois plus nombreux** que ceux de Data Analyst, alors que les seconds sont bien plus visibles dans les formations.

---

## 🧪 Choix techniques

**Aucune dépendance.** Tout tient avec `urllib`, `json`, `csv` et `re`. Rien à installer, rien qui casse à la prochaine mise à jour d'une bibliothèque, et le script tourne sur n'importe quelle machine avec Python.

**Chaque source est isolée.** Si l'API Sirene tombe, les offres sont quand même collectées, et l'inverse est vrai. Une recherche en échec n'interrompt pas les treize autres. Le rapport final liste ce qui n'est pas passé.

**Relances avec attente croissante.** Trois tentatives par appel, sauf sur les codes 400, 401, 403 et 404 : les retenter ne sert à rien, autant échouer tout de suite.

**L'ordre de classification compte.** « Analytics Engineer » est testé avant « Data Engineer », sinon la seconde expression avalerait la première. Même logique pour « Data Scientist » avant « Machine Learning ».

**Les alternances sont détectées sur trois signaux** : le champ `alternance`, la nature du contrat, et l'intitulé. Le champ seul en rate une partie.

**Sortie `.js` en plus du JSON.** Un navigateur bloque `fetch()` sur un fichier ouvert en `file://`. Un fichier `.js` chargé par `<script src>` passe, ce qui permet d'alimenter une page locale sans monter de serveur.

---

## ▶️ Utilisation

```bash
git clone https://github.com/Heltondsm/job-market-pipeline.git
cd job-market-pipeline
cp .env.example .env      # puis renseigner les deux clés
python3 pipeline.py
```

```bash
python3 pipeline.py --offres              # offres seulement
python3 pipeline.py --entreprises         # entreprises seulement
python3 pipeline.py --dept 75 92 93       # départements ciblés
python3 pipeline.py --js                  # écrit aussi les .js
```

### Obtenir les clés

| API | Où | Gratuit |
|---|---|---|
| France Travail Offres v2 | [francetravail.io](https://francetravail.io) | oui |
| INSEE Sirene 3.11 | [portail-api.insee.fr](https://portail-api.insee.fr) | oui |

### Exécution automatique

Sur macOS, avec `launchd`, tous les lundis à 14h :

```xml
<key>StartCalendarInterval</key>
<dict><key>Weekday</key><integer>1</integer><key>Hour</key><integer>14</integer></dict>
```

Sur Linux, en cron : `0 14 * * 1 cd /chemin/job-market-pipeline && python3 pipeline.py`

---

## 📁 Structure

```
job-market-pipeline/
├── pipeline.py          # point d'entrée
├── src/
│   ├── config.py
│   ├── http_client.py
│   ├── france_travail.py
│   ├── sirene.py
│   └── outputs.py
├── data/                # sorties, non versionnées
├── .env.example
└── requirements.txt     # vide, c'est voulu
```

---

## 🔗 Suite du projet

Ces données alimentent aujourd'hui un CRM : [CRM data et agents IA : centraliser opportunités, contacts et échanges](https://github.com/Heltondsm/crm-data-agents-ia), base PostgreSQL alimentée par des API, collecte Python planifiée et opportunités notées par IA.

---

## 📈 Compétences démontrées

### Collecte de données
- ✅ Deux APIs publiques interrogées (OAuth2 France Travail, INSEE Sirene), 14 recherches fusionnées
- ✅ Relances avec attente croissante, sources isolées : une API en panne n'arrête pas l'autre

### Qualité des données
- ✅ Déduplication sur l'identifiant d'offre, classification par famille de métiers avec un ordre de règles vérifié
- ✅ Alternances détectées sur trois signaux, rapport d'exécution qui liste ce qui n'est pas passé

### Automatisation
- ✅ Exécution hebdomadaire planifiée (launchd ou cron), sorties JSON, CSV et JS
- ✅ Aucune dépendance externe : le script tourne sur n'importe quelle machine avec Python

---

## 📧 Contact

**Helton Dos Santos Moreira**
Data Analyst | 10 ans d'expérience business (retail et e-commerce)

- 📧 Email : heltonmail8@gmail.com
- 💼 LinkedIn : [in/helton-dsm-data](https://linkedin.com/in/helton-dsm-data)
- 🐙 GitHub : [Heltondsm](https://github.com/Heltondsm)
- 🌐 Portfolio : [heltondsm.github.io](https://heltondsm.github.io/)

---

## 🔗 Autres projets

- [Data Quality et risque de crédit : fiabiliser un référentiel clients sous Dataiku](https://github.com/Heltondsm/dataiku-data-quality-referentiel-tiers), 12 règles de qualité, SIRENE et BODACC, 4 tableaux de bord, 99 % de l'encours surveillable une fois les SIREN validés, contre 93,8 %
- [Pilotage financier d'une PME : trésorerie, impayés et comparaison au secteur](https://github.com/Heltondsm/pilotage-financier-pme), Airflow, dbt, BigQuery et Power BI, prévision de trésorerie à 4,8 % du réel à 30 jours, 43 contrôles dbt
- [CRM data et agents IA : centraliser opportunités, contacts et échanges](https://github.com/Heltondsm/crm-data-agents-ia), PostgreSQL alimenté par des API, collecte Python planifiée, opportunités notées par IA, testé automatiquement à chaque push
- [Étude de marché par clustering : choisir les pays où exporter de la volaille bio](https://github.com/Heltondsm/python-etude-marche-clustering-pays), ACP, CAH et k-means sur 170 pays, 4 familles, 3 marchés prioritaires
- [Tableau de bord Power BI : portefeuille de projets](https://github.com/Heltondsm/powerbi-portefeuille-projets-rls), 104 projets dans 52 pays, sécurité au niveau des lignes sur 3 rôles, 25 mesures DAX
- [Audit de la qualité des données d'un catalogue e-commerce](https://github.com/Heltondsm/python-audit-donnees-catalogue), 3 sources réconciliées, 9 anomalies, 276 859 € de stock valorisé
- [Pipeline dbt : profils sociodémographiques](https://github.com/Heltondsm/dbt-demographics-pipeline), Snowflake et DuckDB, 26 tests, reproductible en une commande

---

**Projet réalisé en septembre 2026**
