# Credit Risk Model Backtesting & Stability Analysis

🎯 Contexte

Dans le secteur du crédit à la consommation, les modèles de scoring sont utilisés pour estimer la probabilité de défaut d’un client et appuyer les décisions d’octroi de crédit.

Au-delà de la performance instantanée, ces modèles doivent être :
- stables dans le temps,
- interprétables,
- régulièrement contrôlés via des procédures de backtesting,
dans un cadre réglementaire exigeant.

Ce projet vise à développer un outil automatisé de backtesting permettant d’analyser la robustesse temporelle de modèles de scoring crédit.

🧠 Objectifs du projet

- Développer un pipeline de backtesting de modèles de scoring crédit
- Comparer plusieurs modèles selon des métriques métier
- Analyser la stabilité des populations via des indicateurs dédiés
- Proposer une application interactive pour l’analyse des résultats
- Poser les bases d’une industrialisation future

📊 Données

Les données utilisées proviennent du jeu de données "Home Credit Default Risk".
La variable cible représente le défaut de paiement (1 = défaut, 0 = non-défaut).

Les données contiennent :
- des variables socio-démographiques,
- des informations financières,
- des historiques de crédit.

🧪 Modèles implémentés

- Régression logistique : modèle de référence en risque crédit pour son interprétabilité
- Random Forest : modèle non linéaire utilisé à des fins comparatives

🔁 Backtesting & stabilité

Le backtesting est réalisé via un découpage temporel simulé permettant d’évaluer :

- l’évolution des performances (AUC, Gini, KS),
- la stabilité des distributions des variables,
- la dérive de population via le Population Stability Index (PSI).

🖥️ Application interactive

Une application interactive développée en Python permet :
- la sélection du modèle et de la période,
- la visualisation des métriques de performance dans le temps,
- l’analyse des indicateurs de stabilité,
- l’export des résultats pour usage analyste.

