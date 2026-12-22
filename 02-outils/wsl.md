# WSL (Windows Subsystem for Linux)

## À quoi ça sert

Faire tourner un vrai noyau Linux à côté de Windows, dans une machine virtuelle légère.
On y installe une ou plusieurs **distributions** (Ubuntu, Debian...), chacune indépendante.

## Commandes (dans PowerShell)

| Commande | Effet |
|---|---|
| `wsl` | Ouvrir la distribution par défaut |
| `wsl -d Ubuntu-26.04` | Ouvrir une distribution précise |
| `wsl -l -v` | Lister les distributions, leur état (Running / Stopped) et la version de WSL. `*` = par défaut |
| `wsl --list --online` | Distributions disponibles à l'installation |
| `wsl --install -d <nom>` | Installer une distribution |
| `wsl --set-default <nom>` | Choisir la distribution par défaut |
| `wsl --shutdown` | Arrêter toutes les distributions (utile quand WSL se comporte bizarrement) |
| `wsl --terminate <nom>` | Arrêter une seule distribution |
| `wsl --update` | Mettre WSL à jour |

**Premier réflexe en cas de souci : `wsl -l -v`.**

## Passer de Windows à Linux et inversement

| Depuis | Vers | Comment |
|---|---|---|
| Ubuntu | Fichiers Windows | `/mnt/c/Users/...` (lent, à éviter pour travailler) |
| Windows | Fichiers Ubuntu | Explorateur : `\\wsl$\Ubuntu-26.04\home\<utilisateur>` |
| Ubuntu | Programme Windows | Ajouter `.exe` : `explorer.exe .`, `docker.exe desktop status`, `code .` |
| Ubuntu | Dossier courant dans l'Explorateur | `explorer.exe .` |

## À savoir

- La distribution `docker-desktop` appartient à Docker Desktop : ne pas l'utiliser pour travailler
  (pas de `sudo` ni d'`apt`).
- Les noms d'utilisateur Linux sont en minuscules.
