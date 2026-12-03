# Journal des incidents

Un récit par incident : constat, cause, diagnostic, décision, correction et prévention.

## Incident #17 : commits directs sur `main`

### Constat

Le 30/11, entre 15 h 45 et 15 h 57, six commits ont été faits **directement sur `main`** depuis l'éditeur web de GitHub, pour remplir `EQUIPE.md` :

`a426630`, `1cf6c0d`, `b53d85f`, `26cc3b6`, `56c623e`, `1129a7f`.

Leurs messages ne respectaient pas les Conventional Commits, et `main` se retrouvait en avance de 6 commits sur `develop`, ce qui est contraire au GitFlow de l'équipe.

### Cause

Le ruleset de protection des branches n'était pas encore actif : rien n'empêchait de pousser directement sur `main`.

### Diagnostic

```bash
git fetch
git log --oneline --graph --all
gh api "repos/groupe-10-git/gestion-notes/commits?sha=main"
```

- `git log --oneline --graph --all` montre où `main` et `develop` ont divergé.
- `gh api` donne les dates et les auteurs de chaque commit de `main`.

### Décision

Ne **pas** réécrire `main` : pas de `git push --force` sur une branche partagée, car cela casserait le travail des autres membres de l'équipe.

### Correction

```bash
gh pr create --base develop --head main --title "chore: report de main dans develop"
# revue et approbation par un autre membre, puis fusion par « Create a merge commit »
git switch develop && git pull
git rev-list --count develop..main    # 0 : main n'a plus rien que develop n'ait pas
```

1. PR #18 de `main` vers `develop`, fusionnée avec un commit de fusion (`0465873`) : les six commits sont intégrés à `develop` sans réécrire l'historique.
2. PR #19 pour compléter `EQUIPE.md` proprement, par une branche et une pull request.

### Prévention

- Ruleset actif sur `main` et `develop` : pull request obligatoire, 1 approbation, force-push et suppression interdits.
- Fusion par commit de fusion uniquement.
- Consigne à toute l'équipe : ne plus modifier de fichier depuis le site GitHub.

## Incident #53 : la v1.0.0 plante sur un CSV enregistré avec BOM

### Constat

Le 03/12, juste après la publication de la v1.0.0, on a ouvert `donnees/exemple.csv` dans Excel puis on l'a enregistré en « CSV UTF-8 », comme le ferait n'importe quel utilisateur sous Windows. Au lancement, le programme s'arrête :

```
ValueError: could not convert string to float: 'notes sur 20'
```

### Cause

Excel et le Bloc-notes ajoutent un **BOM** (3 octets invisibles) au début des fichiers UTF-8. `lire_csv()` ouvrait le fichier en `utf-8` : le BOM restait collé au début de la première ligne, qui ne commençait donc plus par `#`. La ligne de commentaire était lue comme un étudiant, avec « notes sur 20 » comme note.

### Diagnostic

On a d'abord écrit un test qui reproduit le problème, avec un fichier écrit en `utf-8-sig` (donc avec BOM) :

```bash
git switch -c hotfix/1.0.1 main
pytest tests/test_lecture.py    # 1 failed : ValueError, le bug est reproduit
```

### Correction

Le bug touche la version publiée : la correction part donc de `main`, dans une branche `hotfix/1.0.1`, et pas de `develop`.

```bash
# test(lecture) : le test qui échoue, dans son propre commit
# fix(lecture)  : encoding="utf-8" devient encoding="utf-8-sig" dans lire_csv()
pytest                           # 31 passed
# chore(release) : version 1.0.1 dans pyproject.toml et __init__.py
git push -u origin hotfix/1.0.1  # PR #54 vers main, relue et approuvée
git switch main && git pull
git tag -a v1.0.1 -m "Version 1.0.1 : lecture des CSV avec BOM (#53)"
git push origin v1.0.1           # release v1.0.1 et site publiés par les workflows
```

Ensuite, PR de `main` vers `develop` pour que la correction ne soit pas perdue dans la prochaine version.

### Prévention

- Le test `test_lecture_fichier_avec_bom` reste dans la suite : la CI le relance sur chaque pull request.
- `utf-8-sig` accepte les fichiers avec ou sans BOM, sans rien changer pour les fichiers déjà valides.

Voir aussi les [[Conventions de l'équipe|Conventions-de-l'équipe]].

Retour à l'[[accueil|Home]].
