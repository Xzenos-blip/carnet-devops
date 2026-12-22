# Carnet DevOps

Mon carnet d'apprentissage DevOps : ce que j'installe, les commandes que j'utilise, les problèmes rencontrés
et la façon dont je les ai résolus. Il accompagne le projet **Paperasse**, une application d'échéances
du foyer que je déploie et exploite comme en entreprise :

- [paperasse-app](https://github.com/Xzenos-blip/paperasse-app) : le code de l'application
- [paperasse-infra](https://github.com/Xzenos-blip/paperasse-infra) : l'infrastructure, la CI/CD et les décisions d'architecture
- [Tableau de suivi](https://github.com/users/Xzenos-blip/projects/1) : les tickets, une séance d'environ une heure chacun

## Sommaire

| Section | Contenu |
|---|---|
| [01 - Prérequis](01-prerequis/) | Poste de travail, comptes et accès |
| [02 - Outils](02-outils/) | Une fiche par outil : à quoi il sert, installation, commandes utiles |
| [03 - Séances](03-seances/) | Le compte rendu de chaque séance : objectif, explications, décisions, problèmes |
| [04 - Dépannage](04-depannage.md) | Les erreurs rencontrées : message, cause, solution |
| [05 - Bonnes pratiques](05-bonnes-pratiques.md) | Méthode de travail, conventions, réflexes |
| [06 - Questions d'entretien](06-questions-entretien.md) | Questions types et mes réponses |
| [07 - Glossaire](07-glossaire.md) | Le vocabulaire DevOps expliqué simplement |
| [08 - Raccourcis](08-raccourcis.md) | Raccourcis clavier par outil : Windows, terminal, Bash, VS Code, Obsidian, GitHub |

## Avancement

| Mois | Thème | État |
|---|---|---|
| 1 | Fondations : Linux, Git, Docker, première CI | En cours (ticket 1 terminé) |
| 2 | En ligne : Kubernetes, Helm, Terraform, Ansible, VPS | À venir |
| 3 | GitOps et observabilité : Argo CD, Prometheus, Grafana, Loki | À venir |
| 4 | Sécurité et fiabilité : secrets, sauvegardes, SLO, EKS | À venir |
| 5-6 | Portfolio : passerelle Azure, démo, certification AWS | À venir |

## Lire et modifier ce carnet

Le carnet est écrit en Markdown : il se lit directement sur GitHub, dans VS Code (aperçu avec Ctrl + Maj + V)
ou dans [Obsidian](https://obsidian.md) en ouvrant le dossier comme coffre (« vault »).

Réglages Obsidian conseillés, pour que les liens restent lisibles sur GitHub :
**Paramètres → Fichiers et liens** : désactiver « Utiliser les [[Wikiliens]] » et choisir
« Chemin relatif au fichier » pour le format des nouveaux liens.

Les modifications sont enregistrées dans Git à la fin de chaque séance.
