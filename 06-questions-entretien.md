# 06 - Questions d'entretien

Questions types sur ce que j'ai pratiqué. Pour chacune, ma réponse en quelques phrases :
c'est l'exercice à faire à voix haute avant un entretien.

## Poste de travail et Linux

**Pourquoi travailler sous Linux (WSL) plutôt que directement sous Windows ?**
Les serveurs, les conteneurs et la CI tournent presque tous sous Linux. Travailler sous Linux sur son poste
évite les surprises entre « ça marche chez moi » et la production, et donne les bons réflexes en ligne de commande.

**Quelle différence entre Ubuntu et Debian ?**
Ubuntu est construite à partir de Debian : mêmes commandes et même gestionnaire de paquets. Ubuntu propose des logiciels
plus récents et une version LTS tous les deux ans maintenue cinq ans ; Debian privilégie la stabilité et le minimalisme.
On rencontre Ubuntu sur les serveurs cloud et Debian comme base de nombreuses images Docker.

**Que signifie LTS et pourquoi le privilégier ?**
Long Term Support : une version maintenue (correctifs de sécurité) pendant plusieurs années. Pour un serveur
ou un environnement de travail, on veut de la stabilité et des correctifs, pas des changements fréquents.

## Docker

**Que se passe-t-il quand on tape `docker run hello-world` ?**
Le client `docker` demande au moteur de lancer un conteneur. Le moteur cherche l'image `hello-world` en local, la
télécharge depuis Docker Hub si besoin, crée un conteneur à partir de l'image et le démarre ; le programme affiche
son message et le conteneur s'arrête.

**Le message « cannot connect to the Docker daemon » : que vérifies-tu ?**
D'abord que le moteur tourne (`systemctl status docker` sur un serveur, l'état de Docker Desktop sur un poste).
Ensuite, quel client est utilisé et vers quelle adresse il pointe (`command -v docker`, variable `DOCKER_HOST`,
contexte Docker). Enfin, les droits de l'utilisateur sur le socket Docker.

## Questions de la pull request paperasse-app#1

À traiter pendant la revue de [paperasse-app#1](https://github.com/Xzenos-blip/paperasse-app/pull/1).
Ma réponse sera ajoutée ici après correction.

**Quelles variables d'environnement faut-il fournir à l'application en production ?**
*À compléter.*

**Pourquoi deux sondes différentes, `/health` et `/ready` ?**
*À compléter.*

**Pourquoi les migrations de base de données sont-elles une commande séparée, et pas lancées par l'API au démarrage ?**
*À compléter.*

**Que se passe-t-il si deux workers de rappels tournent en même temps ?**
*À compléter.*
