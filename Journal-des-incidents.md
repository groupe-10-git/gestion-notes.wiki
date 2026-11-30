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

cat > Journal-des-incidents.md << 'EOF'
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

1. PR #18 de `main` vers `develop`, fusionnée avec un commit de fusion (`0465873`) : les six commits sont intégrés à `develop` sans réécrire l'historique.
2. PR #19 pour compléter `EQUIPE.md` proprement, par une branche et une pull request.

### Prévention

- Ruleset actif sur `main` et `develop` : pull request obligatoire, 1 approbation, force-push et suppression interdits.
- Fusion par commit de fusion uniquement.
- Consigne à toute l'équipe : ne plus modifier de fichier depuis le site GitHub.

Voir aussi les [[Conventions de l'équipe|Conventions-de-l'équipe]].

Retour à l'[[accueil|Home]].
