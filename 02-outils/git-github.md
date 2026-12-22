# Git et GitHub

> Fiche de base, à compléter au ticket [#2](https://github.com/Xzenos-blip/paperasse-infra/issues/2)
> (clé SSH, branches, rebase, première pull request).

## À quoi ça sert

- **Git** garde l'historique de chaque modification d'un projet et permet de travailler à plusieurs.
- **GitHub** héberge les dépôts Git et ajoute le travail d'équipe : tickets, pull requests, revues, CI (GitHub Actions).

## Commandes du quotidien

| Commande | Effet |
|---|---|
| `git status` | Fichiers modifiés, branche courante |
| `git switch -c feat/12-sujet` | Créer une branche et s'y placer |
| `git add <fichier>` | Préparer un fichier pour le prochain commit |
| `git commit -m "feat: ..."` | Enregistrer les modifications préparées |
| `git push -u origin <branche>` | Envoyer la branche sur GitHub |
| `git pull` | Récupérer les modifications distantes |
| `git log --oneline -10` | Les 10 derniers commits |
| `git diff` | Ce qui a changé et n'est pas encore préparé |

## GitHub CLI (`gh`)

| Commande | Effet |
|---|---|
| `gh auth status` | Compte connecté et autorisations |
| `gh repo create <nom> --public --clone` | Créer un dépôt et le cloner |
| `gh issue list` / `gh issue view 2` | Tickets |
| `gh pr create` | Ouvrir une pull request depuis la branche courante |
| `gh pr view --web` | Ouvrir la PR dans le navigateur |
| `gh pr checks` | État de la CI d'une PR |

## Fins de ligne

Windows et Linux ne terminent pas les lignes de la même façon (CRLF contre LF). Un script Bash en CRLF
échoue dans un conteneur Linux. Les dépôts du projet contiennent un fichier `.gitattributes` qui impose LF :

```text
* text=auto eol=lf
```
