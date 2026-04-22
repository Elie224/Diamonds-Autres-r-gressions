# Diamonds - Régressions multiples

Ce projet analyse le jeu de données des diamants et compare plusieurs modèles de régression pour prédire le prix des diamants.

## Description du projet

- **Données** : Le jeu de données `diamonds.csv` contient des caractéristiques de diamants (carat, couleur, pureté, etc.) et leur prix.
- **Objectif** : Prédire le prix des diamants à partir de leurs caractéristiques.
- **Méthodes utilisées** :
  - Régression KNN (k plus proches voisins)
  - Arbre de décision (Decision Tree)
  - Forêt aléatoire (Random Forest)

## Étapes principales

1. **Prétraitement**
   - Suppression de colonnes inutiles
   - Encodage des variables catégorielles
2. **Visualisation**
   - Distribution des prix
   - Matrice de corrélation
3. **Modélisation**
   - Séparation des données en train/test
   - Recherche des meilleurs hyperparamètres (GridSearch/RandomizedSearch)
   - Entraînement et évaluation des modèles
4. **Comparaison**
   - Comparaison des performances (RMSE, MAE, R2)
   - Visualisation des résultats

## Résultats

Les trois modèles sont comparés sur la base de leurs performances. Les métriques principales sont :
- **RMSE** (Root Mean Squared Error)
- **MAE** (Mean Absolute Error)
- **R2** (Score de détermination)

## Utilisation

1. Ouvrir le notebook `Diamonds Autres régressions.ipynb` dans Jupyter ou VS Code.
2. Exécuter les cellules dans l’ordre.
3. Les résultats et visualisations s’afficheront au fur et à mesure.

## Dépendances

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Installez-les avec :
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Auteur
- Elie224

## Licence
Ce projet est open-source, sous licence MIT.
