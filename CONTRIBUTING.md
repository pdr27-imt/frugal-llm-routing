# Guide de contribution

Ces règles s'appliquent à toute contribution au dépôt, qu'elle soit écrite à la main ou avec l'aide d'un outil automatisé.

## Principe

Le dépôt est la vitrine du projet : il doit se lire comme celui d'une équipe de recherche expérimentée. Historique clair, changements relus, sources vérifiables.

## Circuit de travail

1. Partir de `main` à jour : `git switch main && git pull`.
2. Créer une branche courte et explicite :
   - `docs/<sujet>` pour la synthèse et le site (ex. `docs/cascades`)
   - `feat/<sujet>` pour du code
   - `fix/<sujet>` pour une correction
   - `chore/<sujet>` pour l'outillage
3. Faire des commits petits et cohérents.
4. Ouvrir une pull request vers `main` et remplir le modèle.
5. Faire relire par **au moins un autre membre**. La personne qui relit approuve ou demande des changements.
6. Fusionner en **squash merge** une fois les contrôles au vert. La branche est supprimée automatiquement.

Personne ne pousse directement sur `main`.

## Messages de commit

- En anglais, à l'impératif, 72 caractères maximum pour la première ligne : `Add cascade comparison table`.
- Une ligne vide, puis le pourquoi si ce n'est pas évident.
- Seul l'auteur humain apparaît : **aucune ligne `Co-authored-by`**, aucune signature ou mention d'outil dans les commits, les pull requests, les issues ou les fichiers.

## Fichiers

- Pas de fichiers ou dossiers de configuration personnels ou d'outils dans le dépôt (dossiers cachés, fichiers d'éditeur, notes locales). Pour les ignorer chez soi sans toucher au `.gitignore` commun, les ajouter dans `.git/info/exclude`.
- Seuls les éléments listés dans `.github/allowed-root.txt` sont acceptés à la racine. Pour en ajouter un, le proposer dans une pull request.
- Pas de binaires, de poids de modèles ni de jeux de données volumineux.

## Rédaction

- Le site est en français. Le code, les noms de variables et les commentaires sont en anglais.
- Toute affirmation chiffrée est sourcée et renvoie à [Références](docs/references.md).
- Toute nouvelle référence est vérifiée sur sa source (arXiv, actes de conférence) avant d'être ajoutée.
- `mkdocs build --strict` doit passer sans avertissement.

## Contrôles automatiques

Chaque pull request vérifie :

- que le site se construit en mode strict ;
- qu'aucun commit ne contient de ligne `Co-authored-by` ;
- que la racine du dépôt ne contient que des éléments autorisés.
