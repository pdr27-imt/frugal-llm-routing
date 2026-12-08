# Proposition d'action

!!! note "Brouillon à affiner après la lecture des articles"

## Objectif de la preuve de concept

Mesurer, sur des tâches où la bonne réponse est vérifiable, combien de coût on économise en orchestrant plusieurs modèles de tailles différentes, par rapport à toujours utiliser le plus gros.

## Dispositif envisagé

- **Modèles** : une même famille en plusieurs tailles, exécutée en local avec Ollama (par exemple Qwen2.5 en 0,5B, 3B et 7B ou 14B). Pas de coût d'API, et des tailles comparables.
- **Données** : GSM8K (mathématiques) et un sous-ensemble de MMLU (QCM). La réponse est vérifiable automatiquement.
- **Alternative sans calcul** : RouterBench, qui fournit des réponses déjà calculées pour de nombreux modèles.

## Stratégies comparées

| Stratégie | Principe |
|---|---|
| Toujours le petit | borne basse de coût |
| Toujours le grand | borne haute de qualité |
| Aléatoire | référence naïve |
| Cascade par cohérence | le petit répond plusieurs fois, on escalade s'il n'est pas d'accord avec lui-même (Yue et al.) |
| Routeur appris simple | embedding de la requête + classifieur (régression logistique ou kNN) |
| Routeur RouteLLM | si le temps le permet |

## Mesures

- Qualité : taux de bonnes réponses.
- Coût : tokens générés pondérés par la taille du modèle, temps de calcul, et si possible énergie.
- Résultat principal : une **courbe qualité-coût** par stratégie, et la part de requêtes envoyée au grand modèle.

## Pourquoi ce choix

Le dispositif est simple, reproductible sur nos machines, et chaque membre peut l'expliquer de bout en bout.
