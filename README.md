# Prédiction du churn client (télécoms)

Projet de modélisation de l'attrition client : identifier les clients susceptibles de quitter l'opérateur et comprendre les facteurs associés au départ, afin d'orienter des actions de rétention.

Auteur : MAMBOUKOU, ISSEA-CEMAC, ISE3 (voie Data Science et Marketing)

## Résumé

- **Objectif** : prédire la probabilité de churn d'un client et en expliquer les déterminants.
- **Données** : 7 043 clients, 19 variables explicatives (profil, services souscrits, contrat, facturation) et une variable cible `Churn` (26,5 % de clients partis).
- **Méthode** : régression logistique (statsmodels) comme modèle de référence, comparée à une forêt aléatoire et à un boosting par gradient en validation croisée.
- **Résultat principal** : AUC de 0,834 sur le jeu de test pour la régression logistique ; les modèles d'arbres font un peu mieux (0,839 à 0,841), mais l'écart n'est pas clairement distinguable du hasard.

## Données
Base publique IBM Telco Customer Churn (IBM Sample Data, disponible sur Kaggle), 7 043 lignes. Il s'agit d'un jeu de données d'exemple : aucune donnée d'une entreprise réelle n'est utilisée.
## Démarche

1. **Qualité des données** : conversion de `TotalCharges`, suppression des 11 lignes manquantes (0,16 %).
2. **Découpage train / test (80 % / 20 %)** effectué **avant toute analyse**, stratifié sur `Churn`. Tout ce qui dépend des données (bornes du capping, tests de pré-sélection, VIF, sélection des variables, seuil) est calculé sur le train seul. Le test sert uniquement à évaluer.
3. **Analyses** univariée et bivariée : tests t de Welch et de Wilcoxon, ANOVA et Kruskal-Wallis, chi-deux et V de Cramér.
4. **Sélection des variables** en trois filtres : association avec le churn, colinéarité (VIF > 10), élimination descendante par test du rapport de vraisemblance. 12 variables sur 19 sont retenues.
5. **Modèle final** : régression logistique, lecture par odds ratios avec intervalles de confiance, qualité d'ajustement (R² de McFadden, Hosmer-Lemeshow).
6. **Comparaison** avec une forêt aléatoire et un boosting par gradient : validation croisée à 5 plis, réglage des hyperparamètres sur le train, évaluation finale unique sur le test, bootstrap des écarts d'AUC, gain cumulé et lift par déciles de risque.
7. **Sauvegarde** du modèle et fonction de prédiction sur de nouveaux clients.

## Résultats

| Modèle | AUC test | Précision moyenne | Rappel au seuil optimal |
|---|---|---|---|
| Régression logistique (12 variables) | 0,834 | 0,616 | 77,8 % |
| Forêt aléatoire | 0,841 | 0,643 | 83,7 % |
| Boosting par gradient | 0,839 | 0,656 | 81,6 % |

- Le tableau compare les trois modèles dans les mêmes conditions (régression logistique en version scikit-learn). La version statsmodels de la section 6 donne des valeurs voisines : AUC test 0,834 et rappel de 77,3 % au seuil optimal.
- Au seuil standard de 0,5, la régression logistique détecte 55,9 % des clients partis ; le seuil optimal (0,29, indice de Youden choisi sur le train) porte ce rappel à 77,3 % au prix d'une précision plus faible (51,3 %). Le bon seuil dépend du coût d'une action de rétention comparé à celui d'un client perdu.
- Les écarts entre modèles sont faibles : +0,007 d'AUC pour la forêt (IC à 95 % de 0,000 à 0,015), +0,005 pour le boosting (IC de -0,003 à 0,014).

## Principaux enseignements (régression logistique, toutes choses égales par ailleurs)

- **Contrat** : par rapport au contrat mensuel, le contrat de deux ans divise la cote de churn par 4 (OR = 0,25).
- **Ancienneté** : chaque mois supplémentaire réduit la cote de churn de 3,2 % (OR = 0,968).
- **Internet** : la fibre optique double la cote de churn par rapport au DSL (OR = 2,10).
- **Paiement** : le chèque électronique augmente la cote de churn de 50 % par rapport au virement automatique (OR = 1,50).

Ces résultats décrivent des associations, pas des causalités.

## Ciblage des clients à risque

Sur le jeu de test (1 407 clients, 374 partis), en classant les clients par risque décroissant avec la régression logistique :

- les 20 % de clients les plus à risque contiennent 49 % des clients partis (lift d'environ 2,5) ;
- le décile le plus risqué affiche 71 % de churn réel (lift de 2,67) ;
- les 30 % de clients les moins risqués ne contiennent que 10 des 374 clients partis (moins de 3 %).

Les trois modèles classent presque de la même façon : le choix de la part de clients à contacter compte davantage que le choix du modèle.

## Limites

- Les données décrivent des clients sous contrat (mensuel, annuel, bisannuel) et à facturation régulière. Chez un opérateur où la majorité des clients sont en prépayé, le churn se définit plutôt par une inactivité prolongée et se prédit avec des variables d'usage (recharges, appels, données, mobile money). Le projet démontre la méthode ; il faudrait l'adapter à ce type de données.
- Une seule base, un seul découpage : les performances sont indicatives.
- Pas de variables temporelles ni d'usage détaillé.

## Relancer le projet

1. Installer Python (3.11 conseillé) puis les bibliothèques :
   ```
   pip install -r requirements.txt
   ```
2. Placer `churn.csv` dans le même dossier que le notebook (ou modifier la variable `FICHIER_CSV`).
3. Ouvrir `Prediction_du_Churn.ipynb` dans Jupyter ou VS Code et exécuter les cellules dans l'ordre.
4. Le dossier `modele_churn/` (modèle et métadonnées) est créé automatiquement. Le fichier `.pickle` doit être regénéré avec la version de statsmodels installée chez vous.

## Structure du dépôt

```
.
├── Prediction_du_Churn.ipynb   # notebook complet
├── churn.csv                                   # données (à placer, voir section Données)
├── requirements.txt
├── README.md
└── modele_churn/                               # généré par le notebook
```
