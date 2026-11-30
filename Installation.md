# Installation

Prérequis : **Python 3.10 ou plus** et **Git**.

Vérification :

```bash
python --version
git --version
```

## 1. Récupérer le projet

```bash
git clone https://github.com/groupe-10-git/gestion-notes.git
cd gestion-notes
git switch develop
```

## 2. Créer l'environnement virtuel

### Windows (Git Bash)

```bash
python -m venv .venv
source .venv/Scripts/activate
```

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Linux et macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Quand l'environnement est actif, `(.venv)` s'affiche devant le prompt. Il faut l'activer à chaque nouveau terminal.

## 3. Installer le projet

```bash
pip install -e ".[dev]"
```

## 4. Vérifier que tout marche

```bash
pytest
ruff check .
python -m gestion_notes donnees/exemple.csv
```

- `pytest` : les tests passent.
- `ruff check .` : `All checks passed!`.
- La dernière commande affiche le classement de la promotion.

## Problèmes fréquents

| Message | Cause | Solution |
|---|---|---|
| `pytest: command not found` ou `ruff: command not found` | l'environnement virtuel n'est pas activé | refaire l'activation de l'étape 2 |
| `python: command not found` (Linux, macOS) | Python s'appelle `python3` | utiliser `python3` à la place |
| l'activation est bloquée dans PowerShell | politique d'exécution des scripts | utiliser Git Bash |

Retour à l'[[accueil|Home]].
