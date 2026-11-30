# Conventions de l'équipe

Résumé des règles de travail du groupe 10.

## GitFlow

- `main` : versions publiées. `develop` : intégration du travail.
- **Jamais de commit direct** sur `main` ni sur `develop` : tout passe par une pull request.
- Une issue = une branche créée depuis `develop` à jour : `feature/<n°>-<sujet>` ou `fix/<n°>-<sujet>`.
- Les branches `main` et `develop` sont protégées : PR obligatoire, 1 approbation, force-push et suppression interdits.
- Ne **jamais modifier un fichier depuis le site GitHub** (bouton crayon) : on travaille en local, sur une branche (voir [[Journal des incidents|Journal-des-incidents]]).

## Conventional Commits

Format, en français et au présent : `type(portée): description`

- **Types** : `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`, `revert`.
- **Portées** : `notes`, `classement`, `stats`, `lecture`, `export`, `cli`, `hooks`, `ci`, `site`, `deps`.
- Exemple : `feat(cli): afficher Admis ou Ajourné`.

## Bonnes pratiques de commit

- Un commit = une modification logique (commit atomique).
- `git add <fichier>`, pas `git add .` ; vérifier avec `git status` et `git diff --staged`.
- Lignes de code de 100 caractères maximum (règle `ruff`).
- Aucun secret et aucun fichier généré (`_site/`, `__pycache__/`, `.venv/`, `dist/`).
- Jamais de `git push --force` sur `main`, `develop` ou une branche dont la PR est en revue.

## Cycle d'une issue

```bash
git switch develop && git pull
git switch -c feature/<n°>-<sujet>
# travailler, petits commits atomiques
git fetch
git rebase -i origin/develop      # nettoyer l'historique avant la PR
pytest && ruff check .
git push -u origin feature/<n°>-<sujet>
gh pr create --base develop --reviewer <relecteur> --fill
```

La description de la PR contient `Closes #<n°>`, ce que fait la PR, comment la tester, et l'usage d'un outil d'IA (non, ou oui avec lequel).

## Conflits

Une fois la PR ouverte, on ne rebase plus : on fusionne `develop` dans sa branche, en local (`git merge origin/develop`), on résout les conflits en gardant toutes les modifications utiles, on relance `pytest` et `ruff check .`, puis on pousse.

## Règles de revue

- Lire l'onglet **Files changed** ; tester en local si besoin (`gh pr checkout <n°>` puis `pytest`).
- Laisser au moins un vrai commentaire sur une ligne précise (question, suggestion, cas limite oublié).
- On commente le code, pas la personne.
- **Approve** si c'est bon, **Request changes** sinon.

## Fusion

Une fois la PR approuvée et toutes les conversations résolues, l'auteur fusionne avec **« Create a merge commit »** (seule méthode autorisée), puis supprime sa branche.

## Wiki

Le wiki est un dépôt Git à part, sans pull request : messages `docs(wiki): …` et `git pull` avant chaque `git push`.

Retour à l'[[accueil|Home]].
