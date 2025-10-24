# Modélisation Quantitative Avancée du Risque de Taux d'Intérêt

![GitHub language count](https://img.shields.io/github/languages/count/VOTRE_NOM_UTILISATEUR/VOTRE_REPO?style=for-the-badge)
![GitHub top language](https://img.shields.io/github/languages/top/VOTRE_NOM_UTILISATEUR/VOTRE_REPO?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)

Ce dépôt contient le code et les ressources pour le projet de recherche "Advanced Quantitative Approaches for Calibration, Optimization and Forecasting of Interest-Rate Risk". Il présente un framework de bout en bout appliqué aux données des bons du Trésor marocain de Bank Al-Maghrib (2021-2025).

---

## 📋 Table des Matières
1. [Objectif du Projet](#-objectif-du-projet)
2. [Contributions Techniques](#-contributions-techniques)
3. [Pipeline de Bout en Bout](#-pipeline-de-bout-en-bout)
4. [📊 Résultats Clés](#-résultats-clés)
5. [🛠️ Technologies et Librairies](#️-technologies-et-librairies)
6. [📂 Structure du Dépôt](#-structure-du-dépôt)
7. [🚀 Comment Reproduire les Résultats](#-comment-reproduire-les-résultats)
8. [Auteurs](#-auteurs)

---

## 🎯 Objectif du Projet

L'objectif de ce projet est de développer et de valider un pipeline intégré qui relie trois tâches traditionnellement distinctes dans la gestion du risque de taux :
1.  **Calibration** de la courbe des taux.
2.  **Optimisation** de portefeuilles à revenu fixe.
3.  **Prévision** des futurs mouvements de taux.

Le framework vise à fournir un outil robuste, précis et opérationnellement tractable pour la gestion des risques sur les marchés obligataires émergents.

## 💡 Contributions Techniques

Notre approche repose sur trois piliers techniques :
-   **Calibration Parcimonieuse** : Utilisation d'un modèle **Nelson-Siegel** à sept nœuds pour capturer la structure (niveau, pente, courbure) de la courbe des taux marocains avec un minimum de paramètres.
-   **Optimisation Stochastique Scalable** : Emploi de l'algorithme **Simultaneous Perturbation Stochastic Approximation (SPSA)** pour maximiser le ratio de Sharpe ex-ante, une méthode sans gradient efficace pour explorer le simplexe des poids d'un portefeuille.
-   **Moteur de Prévision Hybride** : Combinaison d'un modèle statistique linéaire (**auto-ARIMA**) et d'un réseau de neurones non linéaire (**LSTM**) pour prévoir le taux de référence à un an, offrant une couverture contre le risque de mauvaise spécification du modèle.

## 📈 Pipeline de Bout en Bout

Le projet est structuré comme un pipeline modulaire en cinq étapes, permettant des mises à jour futures sans réécrire l'ensemble du système.

![Workflow Diagram](URL_VERS_IMAGE_DU_WORKFLOW_SI_DISPONIBLE)
*(Vous pouvez prendre une capture d'écran de la Figure 1 de votre rapport et l'ajouter au dépôt pour un rendu visuel)*

1.  **Étape 1 : Ingénierie des Données**
    -   Scraping automatisé des bulletins d'adjudication quotidiens de Bank Al-Maghrib via un crawler Selenium.
2.  **Étape 2 : Calibration de la Courbe des Taux**
    -   Ajustement du modèle Nelson-Siegel sur les données scrapées pour obtenir une courbe de taux lisse.
3.  **Étape 3 : Optimisation de Portefeuille**
    -   Maximisation du ratio de Sharpe en utilisant l'algorithme SPSA sur les sept maturités de référence.
4.  **Étape 4 : Prévision du Risque**
    -   Déploiement du double moteur de prévision (ARIMA + LSTM) pour projeter le taux à un an.
5.  **Étape 5 : Validation et Feedback**
    -   Évaluation des performances (RMSE, CVaR, Sharpe réalisé) et boucle de rétroaction pour ajuster les hyperparamètres.

## 📊 Résultats Clés

L'application de ce framework aux données de 2021 à 2025 a démontré :
-   **Réduction de la Volatilité de 23%** par rapport à un portefeuille équipondéré.
-   **Ratio de Sharpe de 1.12 en back-test**, surpassant les benchmarks de référence (0.83 pour un portefeuille équipondéré).
-   **Précision de Prévision Supérieure** du modèle LSTM par rapport au benchmark ARIMA, confirmant la présence de dynamiques non linéaires dans le marché.
-   **Ajustement de Courbe de Haute Fidélité** avec une erreur moyenne inférieure à 4 points de base, validant l'utilisation des facteurs calibrés pour des analyses de risque en aval.

## 🛠️ Technologies et Librairies

-   **Langage** : Python
-   **Data Scraping** : `Selenium`, `BeautifulSoup`
-   **Analyse de Données** : `Pandas`, `NumPy`
-   **Modélisation Statistique** : `pmdarima` (pour auto_ARIMA), `SciPy` (pour curve_fit)
-   **Machine Learning / Deep Learning** : `TensorFlow`/`Keras`, `Scikit-learn`
-   **Visualisation** : `Matplotlib`
-   **Environnement d'Exécution** : **Google Colab** (pour l'accès aux GPU et la gestion des dépendances complexes)

## 📂 Structure du Dépôt

```text
.
├── notebooks/
│   ├── 1_Data_Scraping.ipynb   # Scripts de scraping 
│   ├── 2__Merging_data.ipynb     # fusion des données
│   └── 3_Calibration_Optimization_Forecasting.ipynb 
│
├── data/
│   └── merged_data_2021_2025.csv           # Le panel de données final utilisé pour l'analyse
│
├── .gitignore
└── README.md
```
## 🚀 Comment Reproduire les Résultats
1.  **Cloner le dépôt :**
```Bash
git clone https://github.com/VOTRE_NOM_UTILISATEUR/VOTRE_REPO.git
cd VOTRE_REPO
```
1.  **Utiliser Google Colab :**
En raison des dépendances et de la charge de calcul (notamment pour l'entraînement du LSTM), il est fortement recommandé d'exécuter les notebooks directement dans Google Colab.
-   Uploadez les notebooks du dossier /notebooks sur votre Google Drive.
-   Ouvrez-les avec Google Colaboratory.
-   Les notebooks sont conçus pour installer leurs propres dépendances et utiliser les données fournies.
1.  **Exécuter les Notebooks dans l'ordre :**
Pour une compréhension complète du pipeline, suivez l'ordre numérique des notebooks.
## ✍️ Auteurs
-   **Abderrahim Houbbadi**
-   **Douae Imloul**
