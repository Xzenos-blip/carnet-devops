# Docker

> Fiche de base, à compléter aux tickets [#7](https://github.com/Xzenos-blip/paperasse-infra/issues/7)
> (images, couches, volumes, réseaux) et [#10 à #13](https://github.com/Xzenos-blip/paperasse-infra/milestone/1)
> (Dockerfiles, docker compose).

## À quoi ça sert

Emballer une application avec tout ce dont elle a besoin (système minimal, dépendances, configuration)
dans une **image**, puis la lancer à l'identique partout sous forme de **conteneur** :
sur mon poste, dans la CI, sur un serveur.

## Client et moteur

```text
docker (client) ──── ordres ────► moteur Docker (daemon) ──► conteneurs
```

La commande `docker` n'est qu'un client. Le travail est fait par le **moteur**. Sur mon poste, c'est
Docker Desktop qui le fait tourner, dans sa machine virtuelle `docker-desktop`. Si le moteur est arrêté,
toutes les commandes échouent avec « cannot connect » ou « failed to connect to the docker API ».

## Vérifier que tout va bien

```bash
command -v docker        # /usr/bin/docker = bon client (intégration WSL active)
docker info              # le moteur répond
docker version           # versions du client et du moteur
docker run hello-world   # test complet : téléchargement d'image + lancement d'un conteneur
```

Depuis Ubuntu, pour piloter l'application Docker Desktop elle-même (programme Windows) :

```bash
docker.exe desktop status
docker.exe desktop restart
```

## Commandes de base

| Commande | Effet |
|---|---|
| `docker ps` / `docker ps -a` | Conteneurs en cours / tous |
| `docker images` | Images présentes |
| `docker run --rm -it ubuntu bash` | Lancer un conteneur interactif, supprimé à la sortie |
| `docker logs -f <conteneur>` | Suivre les journaux |
| `docker exec -it <conteneur> bash` | Ouvrir un terminal dans un conteneur qui tourne |
| `docker stop <conteneur>` | Arrêter proprement (signal SIGTERM) |
| `docker system prune` | Nettoyer ce qui ne sert plus |
