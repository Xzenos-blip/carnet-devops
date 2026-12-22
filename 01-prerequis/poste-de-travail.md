# Poste de travail

Objectif : travailler sous Linux depuis Windows, comme sur la plupart des postes DevOps,
avec Docker et un éditeur connecté à Linux.

> Mis en place à la séance du 2026-12-22 (ticket [#1](https://github.com/Xzenos-blip/paperasse-infra/issues/1)).
> Détails et problèmes rencontrés : [compte rendu de séance](../03-seances/2026-12-22-ticket-01-poste-de-travail.md).

## Vue d'ensemble

```text
Windows 11
├── Windows Terminal ──────────────► ouvre Ubuntu par défaut
├── VS Code ───────────────────────► se connecte à Ubuntu (extension WSL)
├── Docker Desktop ────────────────► fait tourner le moteur Docker
│                                     dans sa propre machine virtuelle « docker-desktop »
└── WSL 2
    ├── Ubuntu-26.04  (par défaut) ◄─ là où je travaille : git, docker (client), jq, make...
    └── docker-desktop             ◄─ interne à Docker Desktop, ne pas l'utiliser
```

## 1. WSL 2 et Ubuntu

WSL (Windows Subsystem for Linux) fait tourner un vrai Linux à côté de Windows.

Dans PowerShell :

```powershell
wsl --list --online                 # distributions disponibles
wsl --install -d Ubuntu-26.04       # installer Ubuntu 26.04 LTS
wsl --set-default Ubuntu-26.04      # l'ouvrir par défaut avec la commande « wsl »
wsl -l -v                           # vérifier : Ubuntu-26.04 marqué d'une étoile, version 2
```

À la première ouverture, Ubuntu demande :
- un **nom d'utilisateur** Linux : en minuscules, sans espace ni accent (éviter `admin`, déjà pris par un groupe système) ;
- un **mot de passe** : celui que `sudo` demandera. Rien ne s'affiche pendant la saisie, c'est normal.

Pourquoi Ubuntu plutôt que Debian : voir [séance du 2026-12-22](../03-seances/2026-12-22-ticket-01-poste-de-travail.md#ubuntu-ou-debian).

## 2. Docker Desktop

1. Installer Docker Desktop (moteur WSL 2).
2. **Settings → Resources → WSL integration** : activer **Ubuntu-26.04**, puis **Apply**.
   Sans cela, la commande `docker` d'Ubuntu n'est pas le vrai client Linux.
3. **Settings → General** : cocher « Start Docker Desktop when you sign in to your computer ».

Vérifier depuis Ubuntu :

```bash
command -v docker          # doit afficher /usr/bin/docker (et pas /mnt/c/...)
docker info                # le moteur répond
docker run hello-world     # « Hello from Docker! »
```

Docker Desktop peut couper son moteur après une période d'inactivité (mode économie de ressources),
même avec la fenêtre ouverte. Pour le relancer : bouton dans Docker Desktop, ou `docker.exe desktop restart`.

## 3. Outils de base dans Ubuntu

```bash
sudo apt update && sudo apt install -y git curl jq make shellcheck
```

Une seule installation `apt` à la fois : en lancer deux en parallèle provoque une erreur de verrou.

Fiches : [git](../02-outils/git-github.md), [jq](../02-outils/jq.md), [make](../02-outils/make.md),
[shellcheck](../02-outils/shellcheck.md).

## 4. Windows Terminal

Installé à la main (absent de ce poste malgré Windows 11) : Microsoft Store, ou

```powershell
winget install --id Microsoft.WindowsTerminal -e
```

- Ouvrir : Windows + X → **Terminal**.
- Ubuntu par défaut : **Ctrl + ,** → Démarrage → Profil par défaut → **Ubuntu-26.04** → Enregistrer.
- Nouvel onglet : Ctrl + Maj + T. Copier / coller : **Ctrl + Maj + C / V** (Ctrl + C interrompt la commande).

## 5. VS Code

Extensions installées :

| Extension | Éditeur | Rôle |
|---|---|---|
| WSL | Microsoft | Ouvrir et éditer les fichiers d'Ubuntu, terminal intégré dans Ubuntu |
| Docker (Container Tools) | Microsoft | Voir et gérer conteneurs, images, volumes |
| YAML | Red Hat | Fichiers Kubernetes, compose, CI |
| HashiCorp Terraform | HashiCorp | Terraform (une seule extension Terraform, sinon conflits) |

Non installées, volontairement :
- **Docker DX** : fiable mais signalée comme lente ; les Dockerfiles seront vérifiés dans la CI (hadolint).
- **GitHub Copilot CLI** et suggestions automatiques : désactivées pendant la remise à niveau, pour apprendre les commandes.

Ouvrir un dossier Ubuntu dans VS Code :

```bash
cd ~ && code .        # en bas à gauche : « WSL: Ubuntu-26.04 »
```

## Où ranger ses fichiers

Les projets vont dans le dossier personnel Linux (`~`, soit `/home/<utilisateur>`), par exemple `~/projets`.
Éviter `/mnt/c/...` (le disque Windows vu depuis Linux) : beaucoup plus lent, et source de problèmes de droits.

## Check-list de vérification

- [x] `wsl -l -v` : Ubuntu-26.04 par défaut, version 2
- [x] `command -v docker` affiche `/usr/bin/docker`
- [x] `docker run hello-world` fonctionne depuis Ubuntu
- [x] `git`, `curl`, `jq`, `make`, `shellcheck` répondent à `--version`
- [x] `code .` ouvre VS Code en mode WSL
