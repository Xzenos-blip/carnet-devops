# 04 - Dépannage

Les erreurs rencontrées, classées par outil. Pour chacune : le message, la cause, la solution.
Chercher un message avec Ctrl + F (GitHub) ou la recherche d'Obsidian.

## WSL

### `sudo: command not found` / `apt: command not found` dans WSL

- **Cause** : la distribution ouverte n'est pas Ubuntu. Seule `docker-desktop` (le mini-Linux interne de Docker Desktop)
  était installée, donc ouverte par défaut.
- **Diagnostic** : `wsl -l -v` dans PowerShell.
- **Solution** :
  ```powershell
  wsl --install -d Ubuntu-26.04
  wsl --set-default Ubuntu-26.04
  ```
- Séance : [2026-12-22](03-seances/2026-12-22-ticket-01-poste-de-travail.md)

### `Invalid username. A valid username must start with a lowercase letter...`

- **Cause** : les noms d'utilisateur Linux sont en minuscules.
- **Solution** : choisir un nom en minuscules, sans espace ni accent. Éviter `admin` (groupe système existant).

## Docker

### `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine ... The system cannot find the file specified`

Deux causes cumulées, à vérifier dans cet ordre :

1. **Le moteur Docker est arrêté**, même si la fenêtre Docker Desktop est ouverte : le mode économie de ressources
   le coupe après une période d'inactivité (`Idle:shutdown` dans les journaux `%LOCALAPPDATA%\Docker\log\host\`).
   - Diagnostic : `docker.exe desktop status` (doit afficher `running`).
   - Solution : `docker.exe desktop restart`, ou le bouton de démarrage dans Docker Desktop.
2. **Ubuntu utilise le client Docker de Windows** : `npipe` est un canal nommé Windows. L'intégration WSL n'est pas
   activée pour la distribution.
   - Diagnostic : `command -v docker` affiche `/mnt/c/.../DockerDesktop/resources/bin/docker`
     au lieu de `/usr/bin/docker`.
   - Solution : Docker Desktop → Settings → Resources → WSL integration → activer Ubuntu-26.04 → Apply,
     puis rouvrir le terminal.

### `The command 'docker' could not be found in this WSL 2 distro. We recommend to activate the WSL integration`

- **Cause** : intégration WSL désactivée pour cette distribution (voir ci-dessus).
- **Solution** : activer l'intégration dans les réglages de Docker Desktop.

### `Unit docker.service could not be found` (avec `systemctl status docker`)

- **Pas une erreur** : avec Docker Desktop, le moteur tourne dans la machine virtuelle `docker-desktop`, pas dans Ubuntu.
- **À la place** : `docker info` ou `docker.exe desktop status`.
- `systemctl status docker` servira sur un serveur Linux où Docker est installé directement.

### `Docker Desktop can't be managed from inside a WSL distro. Run "docker.exe desktop status" instead`

- **Cause** : `docker desktop` pilote l'application Windows ; le client Linux ne peut pas le faire.
- **Solution** : `docker.exe desktop <commande>`. Bon signe : le client Linux est bien utilisé.

## Ubuntu / apt

### `Could not get lock /var/lib/dpkg/lock-frontend`

- **Cause** : une autre installation `apt` est en cours.
- **Solution** : attendre la fin de la première, puis relancer.

## Windows

### Pas d'entrée « Terminal » dans Windows + X

- **Cause** : Windows Terminal n'est pas installé.
- **Solution** : Microsoft Store (« Windows Terminal ») ou `winget install --id Microsoft.WindowsTerminal -e`.

## GitHub

### Page « introuvable » (404) sur un tableau ou un dépôt qui existe

- **Cause** : la ressource est privée et le navigateur n'est pas connecté au bon compte.
  GitHub répond 404 plutôt que « accès refusé » pour ne pas révéler l'existence des ressources privées.
- **Solution** : se connecter au compte propriétaire, ou rendre la ressource publique.

### `your authentication token is missing required scopes [read:project]`

- **Cause** : le jeton de `gh` n'a pas l'autorisation d'accéder aux tableaux Projects.
- **Solution** : `gh auth refresh -s project`, puis valider dans le navigateur.
