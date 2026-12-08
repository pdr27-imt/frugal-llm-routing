# 3. Commencer petit, escalader si besoin (cascades)

!!! info "Responsable proposé : Grégoire"

## Ce que la fiche doit établir

- Principe : on interroge d'abord le **petit** modèle, on **évalue** sa réponse, et on passe au modèle suivant seulement si elle ne semble pas fiable.
- Comment juger une réponse sans connaître la bonne : score appris, auto-vérification, cohérence entre plusieurs réponses, confiance du modèle.
- Le compromis : une requête difficile paie le petit **et** le grand modèle. Quand une cascade est-elle rentable ?
- Comparer cascade (décision *après* génération) et routage (décision *avant*).

## Références de départ

| Référence | Ce qu'on en retient |
|---|---|
| Chen, Zaharia & Zou, 2023, *FrugalGPT* (arXiv:2305.05176) | Article fondateur. Cascade d'API de LLM avec un évaluateur appris. Jusqu'à 98 % de coût en moins pour une qualité comparable à GPT-4 sur leurs tâches. **À lire par tous.** |
| Aggarwal et al., 2023, *AutoMix* (arXiv:2310.12963) | Le petit modèle vérifie sa propre réponse. Un routeur (POMDP) décide d'escalader ou non. |
| Yue et al., 2024, *LLM Cascades with Mixture of Thoughts* (ICLR, arXiv:2310.03094) | Signal simple : si plusieurs réponses du petit modèle concordent, on les garde. Sinon, on escalade. **Très facile à implémenter pour la PoC.** |
| Kadavath et al., 2022, *Language Models (Mostly) Know What They Know* (arXiv:2207.05221) | Les LLM sont en partie capables d'estimer leur propre fiabilité. Base théorique de l'auto-évaluation. |

## Plan suggéré

1. Principe et formalisation (coût espéré d'une cascade)
2. Les signaux de décision : appris, auto-vérification, cohérence
3. Résultats annoncés et conditions de validité
4. Cascade ou routage : tableau comparatif
