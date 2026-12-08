# 2. Choisir le modèle avant de répondre (routage)

!!! info "Responsable proposé : Lenny"

## Ce que la fiche doit établir

- Principe : un **routeur** lit la requête et choisit un modèle **avant** toute génération. Un seul modèle est appelé.
- Comment on entraîne un routeur : données de préférences humaines, résultats sur benchmarks, modèle de récompense.
- Les familles de routeurs : classifieur, similarité / kNN, factorisation de matrice, apprentissage contrastif, graphe.
- Les limites : coût d'entraînement, généralisation à de nouveaux modèles ou de nouvelles tâches.

## Références de départ

| Référence | Ce qu'on en retient |
|---|---|
| Ong et al., 2024, *RouteLLM* (arXiv:2406.18665) | Routeur entre un modèle « fort » et un « faible », entraîné sur des préférences humaines (Chatbot Arena). Coût divisé par plus de 2 sans perte de qualité annoncée. Code ouvert, **candidat sérieux pour la PoC**. |
| Ding et al., 2024, *Hybrid LLM* (ICLR, arXiv:2404.14618) | Le routeur prédit la difficulté de la requête. Seuil réglable au moment de l'inférence. Jusqu'à 40 % d'appels en moins au grand modèle. |
| Shnitzer et al., 2023, *LLM Routing with Benchmark Datasets* (arXiv:2309.15789) | Apprend un routeur à partir de benchmarks existants, sans annotation supplémentaire. |
| Lu et al., 2023, *Zooter* (arXiv:2311.08692) | Distille les scores d'un modèle de récompense dans un routeur léger. |
| Hari & Thomson, 2023, *Tryage* (arXiv:2308.11601) | Routeur qui prédit la performance de chaque modèle et intègre des contraintes de l'utilisateur (taille, etc.). |
| Chen et al., 2024, *RouterDC* (arXiv:2409.19886) | Apprentissage contrastif entre requêtes et modèles. |
| Feng et al., 2024, *GraphRouter* (arXiv:2410.03834) | Graphe tâches-requêtes-modèles. Généralise à des modèles jamais vus. |
| Chiang et al., 2024, *Chatbot Arena* (arXiv:2403.04132) | Source des données de préférences utilisées par RouteLLM. |

## Plan suggéré

1. Formalisation : choisir $m^\ast = \arg\max_m \; \hat{q}(x, m) - \lambda \, c(m)$
2. D'où viennent les données d'entraînement
3. Panorama des routeurs (tableau comparatif : signal, données, gain annoncé)
4. Limites et questions ouvertes
