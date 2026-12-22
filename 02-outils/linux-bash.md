# Linux et Bash

> Fiche de base, à compléter aux tickets [#4](https://github.com/Xzenos-blip/paperasse-infra/issues/4)
> (fichiers, droits, processus, services), [#5](https://github.com/Xzenos-blip/paperasse-infra/issues/5)
> (réseau, DNS, TLS) et [#6](https://github.com/Xzenos-blip/paperasse-infra/issues/6) (scripts Bash).

## Se repérer

| Commande | Effet |
|---|---|
| `pwd` | Dossier courant |
| `cd ~` / `cd -` | Aller dans son dossier personnel / revenir au dossier précédent |
| `ls -la` | Lister, fichiers cachés et droits compris |
| `whoami` | Utilisateur courant |
| `command -v <outil>` | Chemin du programme réellement exécuté |
| `cat /etc/os-release` | Distribution et version |

## Paquets (Ubuntu / Debian)

```bash
sudo apt update                    # rafraîchir la liste des paquets disponibles
sudo apt install -y <paquet>       # installer (-y : sans confirmation)
sudo apt upgrade                   # mettre à jour les paquets installés
apt list --installed | grep <nom>  # vérifier si un paquet est installé
```

`sudo` exécute une commande avec les droits administrateur ; il demande le mot de passe Linux.
Une seule commande `apt` à la fois (verrou `/var/lib/dpkg/lock-frontend`).

## Raccourcis du terminal

Liste complète : [Raccourcis](../08-raccourcis.md#terminal-linux-bash).

| Touche | Effet |
|---|---|
| Tab | Compléter un nom de commande ou de fichier |
| Flèche haut | Commande précédente |
| Ctrl + R | Chercher dans l'historique |
| Ctrl + C | Interrompre la commande en cours |
| Ctrl + L | Effacer l'écran |
| Ctrl + Maj + C / V | Copier / coller (Windows Terminal) |

## Services

Sur un serveur Linux classique, les services (Docker, SSH, une base de données...) sont gérés par **systemd** :

```bash
systemctl status <service>     # état
sudo systemctl start <service>
sudo systemctl restart <service>
journalctl -u <service> -f     # journaux en direct
```

Sur mon poste, le moteur Docker n'est **pas** un service d'Ubuntu (il tourne dans Docker Desktop) :
`systemctl status docker` ne trouve rien, c'est normal.
