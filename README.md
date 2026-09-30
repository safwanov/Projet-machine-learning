# Prévision de la volatilité financière par Machine Learning

Projet de fin d'études (Licence Mathématiques et Informatique, FST d'Al Hoceima, 2025).

Le projet prévoit la volatilité de deux actifs (TSLA et SPY) avec des modèles de Machine Learning, puis utilise ces prévisions pour répartir un portefeuille entre les actifs.

## Méthode

- **Données** : historiques de prix téléchargés avec `yfinance`
- **Variables** : rendements, volatilité historique, indicateurs RSI et MACD
- **Modèles comparés** : régression linéaire, Ridge, Random Forest, modèle d'ensemble (Voting Regressor)
- **Évaluation** : erreur quadratique moyenne (MSE)
- **Allocation** : pondération inverse de la volatilité (plus un actif est volatil, moins il pèse dans le portefeuille)
- **Performance de la stratégie** : ratios de Sharpe, Sortino et Calmar

## Résultats

![Comparaison des modèles](graphique1_comparaison.png)

![Évolution du capital](graphique5_capital_rf.png)

Les autres graphiques (régression linéaire, Ridge, Random Forest) sont dans le dépôt.

## Lancer le projet

```bash
pip install pandas numpy scikit-learn matplotlib yfinance jupyter
jupyter notebook projet_pfe_V2.ipynb
```

## Technologies

Python · pandas · NumPy · scikit-learn · matplotlib · yfinance · Jupyter

## Auteur

sazerov
