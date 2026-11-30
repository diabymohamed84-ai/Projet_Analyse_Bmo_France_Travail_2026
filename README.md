# Projet_Analyse_Bmo_France_Travail_2026
Pipeline de nettoyage Python/Pandas et tableau de bord Looker Studio sur les Besoins en Main-d'œuvre (France Travail)

# 💼 Analyse des Besoins en Main-d'Œuvre (BMO) — France Travail

Ce projet analyse les intentions de recrutement des entreprises en France à partir du jeu de données open data de l'enquête **Besoins en Main-d'Œuvre (BMO)** de France Travail. Il s'appuie sur un pipeline d'ingestion et de nettoyage sous **Python / Pandas** et restitue les tendances clés dans un tableau de bord interactif **Google Looker Studio**.

👉 **[Consulter le tableau de bord interactif sur Looker Studio](COLLEZ_VOTRE_LIEN_LOOKER_STUDIO_ICI)**

---

## 📌 Sommaire
- [Présentation du projet](#-présentation-du-projet)
- [Architecture du pipeline](#-architecture-du-pipeline)
- [Technologies utilisées](#-technologies-utilisées)
- [Nettoyage des données (Pandas)](#-nettoyage-des-données-pandas)
- [Visualisations & KPIs (Looker Studio)](#-visualisations--kpis-looker-studio)
- [Structure du dépôt](#-structure-du-dépôt)
- [Comment reproduire le projet](#-comment-reproduire-le-projet)

---

## 🎯 Présentation du projet

L'objectif de cette étude est d'identifier :
* Les **secteurs et métiers les plus recherchés** par les employeurs.
* La **part des recrutements jugés difficiles** par département / région.
* L'impact de la **saisonnalité** sur les projets d'embauche.

---

## 🏗️ Architecture du pipeline

[Données ouvertes BMO (Open Data / France Travail)]
│
▼
[Google Colab — Script Python / Pandas]
• Normalisation des entêtes & encodage
• Traitement des doublons & valeurs manquantes
• Typage strict des variables (Codes géo vs Métriques)
│
▼
[bmo_propre.csv]
│
▼
[Google Looker Studio — Dashboard]
• Fiches KPI (Total projets, Taux de difficulté)
• Bar charts (Top 10 métiers sous tension)
• Filtres par région, département et secteur


---

## 🛠️ Technologies utilisées

* **Langage & Traitement :** Python 3, Pandas, NumPy
* **Environnement de calcul :** Google Colab
* **Visualisation :** Google Looker Studio
* **Données brutes :** Enquête BMO — Open Data France Travail / data.gouv.fr

---

## 🧹 Nettoyage des données (Pandas)

Le script automatisé dans `nettoyage_bmo_france_travail.ipynb` exécute les transformations suivantes :
1. **Standardisation des en-têtes :** Suppression des accents, mise en minuscules et remplacement des caractères spéciaux par des `_`.
2. **Conservation des identifiants géographiques :** Maintien du format texte (`str`) sur les codes départements et régions pour préserver les zéros initiaux (ex: `01`, `06`).
3. **Purger et Formater :** Nettoyage des chaînes de caractères (espaces superflus) et conversion des taux/projets numériques en types `float` / `int`.
4. **Déduplication :** Suppression des entrées dupliquées et élimination des lignes vides.

---

## 📊 Visualisations & KPIs (Looker Studio)

Le rapport Looker Studio comporte :
* **Indicateurs clés (Scorecards) :** Volume total de projets de recrutement et taux moyen de projets d'embauche difficiles.
* **Top Métiers :** Bar chart dynamique affichant les professions qui recrutent le plus.
* **Carte / Ventilation par territoire :** Comparaison des besoins de main-d'œuvre par région / département.
* **Filtres interactifs :** Déroulants par secteur d'activité, zone géographique et saisonnalité.

---

## 📂 Structure du dépôt

```text
.
├── README.md                           # Documentation du projet
├── bmo_propre.csv                      # Données nettoyées et prêtes pour Looker Studio
└── nettoyage_bmo_france_travail.ipynb  # Notebook Python de préparation des données













