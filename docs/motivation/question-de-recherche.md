# Question de recherche

!!! note "Brouillon à valider avec l'encadrant"

## Constat

- La qualité d'un LLM augmente avec sa taille, mais son coût d'inférence aussi (Kaplan et al., 2020).
- Les requêtes réelles sont hétérogènes : une partie est simple (reformulation, question factuelle courte), une autre demande un raisonnement long.
- Envoyer toutes les requêtes au plus gros modèle gaspille donc des ressources. Les envoyer toutes au plus petit dégrade la qualité.

## Question principale

> Pour une charge de requêtes hétérogène, quelle stratégie d'orchestration entre plusieurs LLM de tailles différentes offre le meilleur compromis entre **qualité des réponses** et **coût** (tokens, calcul, énergie), sous une contrainte de budget ?

## Sous-questions

1. Qu'est-ce qu'une architecture multi-LLM, et quelles familles existent (ensembles, routage, cascades, multi-agents) ?
2. Peut-on prédire, **avant** de générer, quel modèle suffira pour une requête ? (routage)
3. Peut-on juger, **après** une première réponse d'un petit modèle, s'il faut escalader ? (cascades)
4. Comment un orchestrateur peut-il tenir un budget global de tokens, et quels outils existants le permettent ?

## Hypothèse de travail

Sur des tâches mesurables (mathématiques, QCM), une stratégie de routage ou de cascade simple doit atteindre une qualité proche du plus gros modèle pour une fraction de son coût. Le gain dépend de la proportion de requêtes « faciles ».
