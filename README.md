# 📊 Analyse de la Tension des Métiers - Recrutement 2026

## 🎯 Objectif du Projet
L'objectif de ce projet est de transformer des données de recrutement brutes en un outil d'aide à la décision. Le dashboard permet d'identifier les zones de "tension" (difficulté de recrutement) par département et par région afin d'ajuster les stratégies de sourcing.

## 🛠️ Stack Technique
- **Langage de Programmation :** Python (Pandas, NumPy) pour le nettoyage et la préparation des données.
- **Analyse de données :** Power BI Desktop.
- **Visualisation :** KPIs, Treemaps, et Graphiques de comparaison.
- **Calculs :** DAX (pour le calcul du Taux de Tension).

## ⚙️ Méthodologie (Workflow)
1. **Extraction :** Importation des données brutes.
2. **Nettoyage (Python) :** Utilisation d'un script Python pour traiter les valeurs manquantes, normaliser les noms de départements et préparer le dataset pour Power BI.
3. **Modélisation :** Création des relations et des mesures calculées en DAX.
4. **Visualisation :** Conception d'un cockpit interactif pour le pilotage du recrutement.

## 🚀 Aperçu du Dashboard
*(<img width="1920" height="1040" alt="vue_generale_bmo png2" src="https://github.com/user-attachments/assets/cf776118-41f6-4720-9dbe-a02163d6152a" />
)*
![Capture d'écran du Dashboard](<img width="1920" height="1040" alt="vue_generale_bmo" src="https://github.com/user-attachments/assets/2c4083db-8771-415b-a6f6-1a4bba4320c2" />
)

## 📈 Analyse & Insights
Grâce à ce rapport, j'ai pu mettre en évidence :
- **Constat Global :** La tension du recrutement est répartie de manière homogène sur plusieurs régions, indiquant un problème structurel de manque de candidats qualifiés.
- **Observation :** Certains métiers transverses présentent des pics de tension indépendamment de la zone géographique.
- **L'impact :** Le dashboard permet de suivre l'évolution de cette tension en temps réel pour ajuster les canaux de diffusion des offres et optimiser le sourcing.

## 📁 Contenu du dépôt
- `BMO_france travaille.pbix` : Le fichier source Power BI.
- `cleaning_script.py` : https://colab.research.google.com/drive/11BT0vGQs_wgaGweQQVNEknDul6pz85po?usp=drive_link Le script Python utilisé pour le nettoyage.
- `data.csv` : Le jeu de données utilisé.
- `/visuals` : Dossier contenant les captures d'écran du rapport.



