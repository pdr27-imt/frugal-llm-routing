# 1. Pourquoi plusieurs LLM ?

!!! info "Responsable proposé : Augustin"

## Ce que la fiche doit établir

- Définir une **architecture multi-IA / multi-LLM** et la distinguer de notions voisines : Mixture-of-Experts (routage *à l'intérieur* d'un modèle), ensembles, systèmes multi-agents.
- Expliquer **pourquoi** combiner plusieurs modèles : coût, latence, énergie, spécialisation, robustesse.
- Donner des ordres de grandeur : écart de prix ou de calcul entre un petit et un grand modèle.
- Proposer une **taxonomie** qui structure la suite : avant la génération (routage), après la génération (cascade), pendant ou en combinant (ensembles, multi-agents).

## Références de départ

| Référence | Ce qu'on en retient |
|---|---|
| Varangot-Reille et al., 2025, *Doing More with Less* (arXiv:2502.00409) | Revue récente des stratégies de routage pour économiser les ressources. **Point d'entrée de toute l'équipe**, à lire en premier. |
| Kaplan et al., 2020, *Scaling Laws* (arXiv:2001.08361) | La performance croît avec la taille, donc le coût : justifie le problème. |
| Shazeer et al., 2017, *Sparsely-Gated Mixture-of-Experts* (arXiv:1701.06538) | Ancêtre conceptuel : un « gating network » choisit des experts dans un même réseau. |
| Jiang et al., 2023, *LLM-Blender* (arXiv:2306.02561) | Ensemble : classe plusieurs réponses et les fusionne. Meilleure qualité, mais coût cumulé. |
| Wang et al., 2024, *Mixture-of-Agents* (arXiv:2406.04692) | Plusieurs LLM en couches qui s'appuient sur les réponses des autres. Montre l'autre extrême : plus de qualité, plus de coût. |
| Leviathan et al., 2023, *Speculative Decoding* (arXiv:2211.17192) | Autre façon de combiner petit et grand modèle : le petit propose, le grand vérifie. |

## Plan suggéré

1. Le problème : coût et hétérogénéité des requêtes
2. Définitions et taxonomie
3. Ensembles et multi-agents : qualité au prix d'un coût plus élevé
4. Transition vers le routage et les cascades
