# Supervised & Unsupervised Machine Learning Projects

Ce repository contient trois projets de machine learning appliqués à des cas d'usage réels : deux projets d'apprentissage supervisé et un projet d'apprentissage non supervisé.

## Structure du Repository

```
├── supervised/
│   ├── conversion_rate/
│   │   ├── conversion_rate.ipynb
│   │   ├── conversion_data_train.csv
│   │   └── conversion_data_test.csv
│   └── walmart/
│       ├── walmart.ipynb
│       └── Walmart_Store_sales.csv
└── unsupervised/
    └── uber/
        ├── uber.ipynb
        └── uber-raw-data-apr14.csv
```

---

## 🎯 Projets

### 1. Conversion Rate Challenge (Supervisé - Classification)

**Objectif** : Prédire si un utilisateur va s'abonner à la newsletter du site www.datascienceweekly.org.

**Type** : Classification binaire (compétition type Kaggle)

**Modèles utilisés** :
- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier
- Voting Classifier (ensemble)

**Techniques appliquées** :
- Preprocessing : StandardScaler, OneHotEncoder
- Feature selection : SequentialFeatureSelector
- Gestion du déséquilibre : SMOTE
- Optimisation : GridSearchCV
- Évaluation : F1-score, ROC curves, matrices de confusion

**Fichiers** :
- `conversion_rate.ipynb` : notebook complet
- `conversion_data_train.csv` : données d'entraînement
- `conversion_data_test.csv` : données de test

---

### 2. Walmart Sales Prediction (Supervisé - Régression)

**Objectif** : Prédire les ventes hebdomadaires des magasins Walmart.

**Type** : Régression

**Modèles utilisés** :
- Linear Regression
- Ridge Regression
- Lasso Regression

**Techniques appliquées** :
- Pipeline sklearn complet
- Preprocessing : SimpleImputer, StandardScaler, OneHotEncoder
- Optimisation : GridSearchCV pour Ridge/Lasso
- Évaluation : R², RMSE, MAE

**Fichiers** :
- `walmart.ipynb` : notebook complet
- `Walmart_Store_sales.csv` : données de ventes

---

### 3. Uber Hot-Zones (Non-supervisé - Clustering)

**Objectif** : Identifier les zones chaudes (hot-zones) pour optimiser le positionnement des chauffeurs Uber à New York.

**Type** : Clustering spatial

**Modèles utilisés** :
- K-Means Clustering
- DBSCAN

**Techniques appliquées** :
- Analyse spatiale (longitude, latitude)
- StandardScaler pour normalisation
- Optimisation du nombre de clusters (méthode du coude)
- Analyse temporelle (comparaison par jour de la semaine)

**Fichiers** :
- `uber.ipynb` : notebook complet
- `uber-raw-data-apr14.csv` : données de trajets Uber (avril 2014)

---

## Technologies & Librairies

**Python 3.x**

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
```

## Installation

```bash
# Cloner le repository
git clone https://github.com/julietteRDC/Supervised_Unsupervised_ML.git
cd Supervised_Unsupervised_ML

# Installer les dépendances
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

## Utilisation

Chaque projet est contenu dans un notebook Jupyter autonome :

```bash
jupyter notebook conversion_rate.ipynb
jupyter notebook walmart.ipynb
jupyter notebook uber.ipynb
```

## Résultats

### Conversion Rate Challenge
- Meilleur modèle évalué via F1-score sur test set
- Comparaison de multiples approches (classifiers + ensemble methods)
- Soumission type compétition Kaggle

### Walmart Sales
- Modèles de régression optimisés via GridSearchCV
- Métriques : R², RMSE, MAE
- Pipeline end-to-end pour preprocessing et prédiction

### Uber Clustering
- Identification automatique des zones de forte demande
- Comparaison K-Means vs DBSCAN
- Analyse temporelle par jour de la semaine
