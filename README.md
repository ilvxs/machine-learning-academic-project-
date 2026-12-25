# Machine Learning - Projet académique

## Contexte académique

- Établissement : ENSA Al Hoceima
- Filière : TDIA
- Niveau : TDIA2 - Semestre 3
- Module : Apprentissage automatique
- Encadrant : Pr. I. El Hammouti
- Année universitaire : 2026/2027
- Réalisé par : Iliass AKKOUH & Bouchra RIABI

## Présentation du projet

Ce mini-projet a pour objectif de mettre en pratique les différentes étapes d'un projet de Machine Learning, depuis l'analyse exploratoire
et le prétraitement des données jusqu'à l'évaluation et la comparaison des modèles d'apprentissage supervisé.

Le projet traite deux types de problèmes :
- Classification
- Régression

## Datasets

### Classification : Adult Census Income

Objectif : prédire si le revenu annuel d'une personne dépasse 50 000 $, à partir de ses caractéristiques démographiques et professionnelles.

Source : [Kaggle — Adult Census Income](https://www.kaggle.com/datasets/uciml/adult-census-income)

### Régression : Automobile

Objectif : prédire le prix d'une voiture à partir de ses caractéristiques techniques et commerciales.

Source : [Kaggle — Automobile](https://www.kaggle.com/datasets/fazilbtopal/auto85)

## Méthodologie

### 1. Analyse et compréhension des données

- Présentation des datasets et des variables
- Identification des variables cibles
- Statistiques descriptives
- Détection des valeurs manquantes
- Détection des valeurs aberrantes
- Analyse des distributions
- Analyse des corrélations

### 2. Prétraitement des données

- Traitement des valeurs manquantes
- Traitement des valeurs aberrantes si nécessaire
- Encodage des variables catégorielles
- Normalisation ou standardisation
- Séparation des données en Train et Test
- Validation croisée

### 3. Modélisation

#### Classification

- Régression logistique
- Arbre de décision
- K-Nearest Neighbors (KNN)
- Random Forest
- Gradient Boosting

#### Régression

- Régression linéaire simple
- Régression linéaire multiple
- Régression Ridge
- Régression Lasso

### 4. Évaluation des modèles

#### Classification

- Accuracy
- Precision
- Recall
- F1-score
- Matrice de confusion
- Classification report

#### Régression

- Mean Squared Error (MSE)
- Coefficient de détermination (R²)

### 5. Comparaison et interprétation

- Comparaison des performances
- Identification du meilleur modèle
- Analyse de la robustesse des modèles
- Étude de l'impact du prétraitement
- Conclusion générale

## Structure du projet

```text
Projet_Machine_Learning/
├── datasets/
│   ├── adult.csv
│   └── automobile.csv
├── notebooks/
│   ├── classification.ipynb
│   └── regression.ipynb
├── report/
├── .gitignore
├── requirements.txt
└── README.md
```

## Technologies utilisées

- Python 3.14
- Visual Studio Code
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git et GitHub

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/ilvxs/machine-learning-academic-project-.git
cd machine-learning-academic-project-
```

Installer les dépendances :

```bash
python -m pip install -r requirements.txt
```

Télécharger les datasets depuis Kaggle et placer les fichiers CSV dans le dossier `datasets/`.

Ouvrir le projet dans VS Code :

```bash
code .
```

Sélectionner le kernel Python et exécuter les notebooks.


