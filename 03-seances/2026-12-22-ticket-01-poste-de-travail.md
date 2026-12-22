# 2026-12-22 - Ticket #1 : poste de travail

Ticket : [paperasse-infra#1](https://github.com/Xzenos-blip/paperasse-infra/issues/1) — terminé.
Procédure complète : [Poste de travail](../01-prerequis/poste-de-travail.md).

## Objectif

Un environnement Linux complet sous Windows : WSL 2 avec Ubuntu, Docker Desktop, VS Code connecté à WSL.

## Résultat

| Élément | État |
|---|---|
| WSL | Ubuntu 26.04 LTS, distribution par défaut |
| Docker | Docker Desktop, moteur 29.10.2, intégration WSL activée |
| Outils | git 2.53.0, curl 8.18.0, jq 1.8.1, GNU Make 4.4.1, shellcheck |
| Terminal | Windows Terminal, Ubuntu par défaut |
| VS Code | Connecté à WSL |

## Ce que j'ai appris

### Ubuntu ou Debian

Ubuntu est construite à partir de Debian : mêmes commandes, même gestionnaire de paquets (`apt`).

| | Ubuntu | Debian |
|---|---|---|
| Philosophie | Pratique et à jour, soutenue par Canonical | Communautaire, très stable, minimaliste |
| Logiciels | Plus récents | Plus anciens mais éprouvés |
| Documentation | La plus abondante | Abondante |
| En entreprise | Très courante sur les serveurs cloud | Très courante comme base d'images Docker |

Choix : **Ubuntu 26.04 LTS**, car les documentations DevOps donnent leurs instructions pour Ubuntu en premier
et le futur serveur tournera probablement sous Ubuntu. On prend la version LTS avec un numéro explicite.

### jq, make, shellcheck

- **jq** : extraire des informations d'une réponse JSON. Fiche : [jq](../02-outils/jq.md).
- **make** : menu de commandes du projet (`make test`, `make up`). Fiche : [make](../02-outils/make.md).
- **shellcheck** : correcteur des scripts Bash. Fiche : [shellcheck](../02-outils/shellcheck.md).

### Client et moteur Docker

La commande `docker` n'est qu'un client qui envoie des ordres au moteur. Avec Docker Desktop,
le moteur tourne dans sa propre machine virtuelle (`docker-desktop`), pas dans Ubuntu.

### Choix d'extensions VS Code

- **Docker** (Microsoft) pour gérer les conteneurs ; **Docker DX** écartée pour l'instant : éditeur fiable
  (Docker Inc., environ 2,9 millions d'installations), mais une note de 2,9/5 due à une installation forcée
  en 2025 (reconnue par Docker) et à des lenteurs signalées. Les Dockerfiles seront vérifiés en CI (hadolint).
- **HashiCorp Terraform** : l'extension officielle ; une seule extension Terraform pour éviter les conflits.
- **GitHub Copilot CLI** refusé, et suggestions automatiques à désactiver pendant la remise à niveau.

## Problèmes rencontrés

Détails et solutions dans [Dépannage](../04-depannage.md) :

1. `sudo` et `apt` introuvables : Ubuntu n'était pas installé, seule `docker-desktop` existait.
2. Nom d'utilisateur Linux refusé : il doit être en minuscules.
3. `failed to connect to the docker API at npipe:...` : moteur Docker éteint par le mode économie,
   et client Docker Windows utilisé depuis Ubuntu faute d'intégration WSL.
4. `systemctl status docker` sans résultat : normal avec Docker Desktop.
5. `docker desktop status` refusé depuis Ubuntu : utiliser `docker.exe`.
6. Windows Terminal absent : installé via le Microsoft Store ou winget.

## À retenir

- `wsl -l -v` est le premier réflexe quand WSL se comporte bizarrement.
- `command -v <outil>` montre quel programme est réellement exécuté.
- Lire le message d'erreur en entier : l'adresse `npipe` trahissait un client Windows.
- Un ticket fermé garde la trace de ce qui a été fait et pourquoi (cases cochées, compte rendu en commentaire).
