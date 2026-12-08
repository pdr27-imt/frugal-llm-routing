# 4. Agents, budget et outils existants

!!! info "Responsable proposé : Axel"

## Ce que la fiche doit établir

- Le cas où **un LLM orchestre** d'autres modèles : il planifie, découpe la tâche, choisit qui exécute.
- La **gestion d'un budget de tokens** : budget par requête, budget global, compromis qualité / coût mesuré comment ?
- Les **outils disponibles aujourd'hui** (open source et commerciaux) et ce qu'ils font vraiment.
- **Comment on évalue** un système de routage : benchmarks, métriques, courbes qualité-coût.

## Références de départ

| Référence | Ce qu'on en retient |
|---|---|
| Shen et al., 2023, *HuggingGPT* (arXiv:2303.17580) | Un LLM contrôleur planifie la tâche et choisit des modèles spécialisés sur Hugging Face. Le plus proche de « l'agent orchestrateur » du sujet. |
| Wu et al., 2023, *AutoGen* (arXiv:2308.08155) | Framework de conversation multi-agents. Montre l'orchestration côté logiciel. |
| Han et al., 2024, *Token-Budget-Aware LLM Reasoning* (arXiv:2412.18547) | Estimer un budget de tokens par problème et le donner au modèle pour raccourcir son raisonnement. |
| Hu et al., 2024, *RouterBench* (arXiv:2403.12031) | Benchmark et cadre d'évaluation des routeurs, avec des réponses pré-calculées de nombreux modèles. **Utile pour la PoC sans payer d'API.** |

## Outils à examiner

À décrire en une ou deux phrases chacun, après vérification sur leur documentation actuelle :

- **RouteLLM** (open source) : implémentation des routeurs de l'article.
- **LiteLLM** (open source) : passerelle unique vers de nombreux fournisseurs, avec suivi des coûts, budgets et repli automatique.
- **OpenRouter** : agrégateur d'API de modèles, avec une option de choix automatique du modèle.
- **Not Diamond**, **Martian** : routeurs commerciaux.
- **Ollama** : exécution locale de petits modèles (Qwen, Llama, Mistral…), utile pour la PoC.

## Plan suggéré

1. Orchestration par un LLM : HuggingGPT, AutoGen
2. Le budget de tokens comme contrainte
3. Panorama des outils (tableau : open source ?, type de routage, budget ?)
4. Évaluer un système : métriques et benchmarks
