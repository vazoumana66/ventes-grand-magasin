# Ventes d'un grand magasin

Performance, profils de vendeurs et prévision à partir de 41 629 relevés journaliers : 19 vendeurs, sept départements, 2017 à 2022.

📄 [Rapport](rapport.pdf) · 📓 [Notebook](analyse_ventes.ipynb)

## Résultats

**Le magasin a gardé ses clients, mais chacun achète deux fois moins d'articles, à un prix deux fois plus bas.**

<img src="figures/decomposition.png" width="85%" alt="Clients, articles par client, prix par article et chiffre d'affaires">

| Indicateur | 2017-2022 |
| --- | --- |
| Chiffre d'affaires | 179,2 millions |
| Écart à l'objectif | −3,5 % |
| Marge moyenne | 26,2 % |
| Chiffre d'affaires de 2022, par rapport à 2018 | −80 % |

- **Trois profils de vendeurs** : volume, intermédiaire et marge élevée. Ils suivent le département plus que la personne.
- **Prévision fragile** : répéter les douze derniers mois fait mieux que l'ARIMA trois années sur quatre.

<img src="figures/vendeurs.png" width="85%" alt="Profils des vendeurs sur les deux premiers axes de l'ACP">

## Démarche

1. Contrôle et mise en forme des données
2. Analyse des objectifs, des marges et des départements
3. Décomposition de la baisse du chiffre d'affaires
4. ACP et K-means sur les vendeurs
5. Régression du chiffre d'affaires journalier
6. Prévision par ARIMA, évaluée année par année

## Recommandations

- Relancer la dépense par client
- Comprendre la baisse du prix par article
- Fixer des objectifs propres à chaque rayon
- Réviser les objectifs chaque trimestre

## Utilisation

Python 3.12. Le fichier de données se place dans [`data/`](data/).

```bash
pip install -r requirements.txt
jupyter notebook analyse_ventes.ipynb
```

## Outils

Python · pandas · scikit-learn · statsmodels · matplotlib

## Auteurs

KANTE Vazoumana · KONE Gnidian Carine Zenab · N'GUESSAN N'Da Axel William · OULOBO Elmas Trésor  
Master 1 Data Science & IA, Université Félix Houphouët-Boigny

Données : fichier fourni dans le cadre du cours, non redistribué
