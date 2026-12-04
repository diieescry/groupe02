# OPSH – Mini Shell en Python

**Réalisé par : Malak Alouan**
               **Yassine Sebati**
               **Firdaousse Belaili**
               **Aya Elasri**
**UIR / ESIN – Systèmes d’exploitation**

## Description du projet

OPSH est un mini-shell développé en Python dans le cadre du cours de Systèmes d’exploitation. Il reprend le principe d’un terminal : l’utilisateur saisit une commande après `opsh>` et le programme l’analyse pour la traiter.

Le projet est organisé en plusieurs fichiers :
- `opsh.py` : programme principal, boucle de lecture et coordination des commandes.
- `parser.py` : analyse et découpage des commandes.
- `builtins.py` : commandes internes pour gérer les fichiers et les dossiers.
- `redirections.py` : fonction de redirection de sortie vers un fichier.
- `pipes.py` : communication entre deux commandes avec `subprocess`.
- `processes.py` : lancement d’une commande en arrière-plan.
- `signals.py` : gestion de certains signaux du système.

## Commandes internes présentes

| Commande | Fonction |
|---|---|
| `go` | Changer de répertoire |
| `path` | Afficher le répertoire courant |
| `say` | Afficher un texte |
| `info` | Afficher l’aide |
| `past` | Afficher l’historique de la session |
| `osinfo` | Afficher les informations du projet |
| `list` | Lister les fichiers |
| `show` | Lire un fichier |
| `copy` | Copier un fichier |
| `move` | Déplacer ou renommer un fichier |
| `del` | Supprimer un fichier |
| `newdir` | Créer un dossier |
| `newfile` | Créer un fichier |

Le code contient également une logique pour les redirections (`<`, `>`, `>>`) et les pipes avec l’opérateur `->`.

## Prérequis

- Python 3.
- Linux ou WSL : le programme utilise des fonctions Unix comme `os.fork()` et `os.execvp()`.
- Les modules Python standards utilisés dans les fichiers.

## Instructions d’exécution

1. Ouvrir un terminal Linux/WSL dans le dossier du projet, là où se trouve `opsh.py`.
2. Vérifier la syntaxe des fichiers :

```bash
python3 -m py_compile opsh.py parser.py builtins.py redirections.py pipes.py processes.py signals.py
```

3. Lancer le programme :

```bash
python3 opsh.py
```

4. Quand l’invite `opsh>` apparaît, essayer par exemple :

```text
opsh> osinfo
opsh> path
opsh> say Bonjour
opsh> list
opsh> info
opsh> quit
```

## Remarque

Cette version est une base de projet en cours de développement. La vérification de syntaxe ne garantit pas que toutes les fonctionnalités sont opérationnelles. L’exécution des commandes externes, les redirections et le mode arrière-plan doivent encore être testés et finalisés avant une démonstration complète. Le projet est prévu pour Linux/WSL, et non pour une exécution native sous Windows.
