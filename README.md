# Frugal LLM Routing

Projet De Recherche (PDR) 2026-2027, IMT Nord Europe.

## Sujet

Concevoir un agent orchestrateur qui confie chaque requête au **plus petit modèle de langage capable d'y répondre correctement**, tout en gérant un budget de tokens. Le projet commence par un état de l'art (architectures multi-LLM, routage, cascades), puis une preuve de concept.

## Équipe

- Lenny Murte
- Augustin Auriol
- Grégoire Desparain
- Axel

Encadrant : Guillaume Lozenguez (IMT Nord Europe).

## Organisation du dépôt

```
.
├── README.md          # ce fichier
├── CONTRIBUTING.md    # règles de travail de l'équipe
├── mkdocs.yml         # configuration du site
├── requirements.txt   # dépendances pour construire le site
└── docs/              # contenu du site (Markdown)
    ├── index.md
    ├── motivation/    # synthèse bibliographique, une fiche par section
    ├── proposition.md # preuve de concept envisagée
    ├── planning.md
    └── references.md
```

Le code de la preuve de concept arrivera ensuite dans `src/` et `notebooks/`.

## Construire le site

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # aperçu sur http://127.0.0.1:8000
mkdocs build      # génère le site dans site/
```

Le site est publié automatiquement à chaque mise à jour de `main` : https://pdr27-imt.github.io/frugal-llm-routing/

## Contribuer

Tout passe par une branche et une pull request relue par un autre membre. Les règles sont dans [CONTRIBUTING.md](CONTRIBUTING.md).
