# 05 - Bonnes pratiques

## Comment on travaille

- **Un ticket = une séance d'environ une heure**, avec un objectif, ce qu'on apprend et des critères de fin.
- **J'écris l'infrastructure moi-même.** Claude explique, relit mes pull requests et donne des pistes avant les solutions.
  Le but : pouvoir défendre chaque choix en entretien.
- **Chaque séance se termine par une trace** : ticket mis à jour (cases cochées, compte rendu en commentaire),
  page de séance dans ce carnet, ticket fermé.
- Fermer un ticket : **Close as completed** quand le travail est fait, **Close as not planned** s'il est abandonné ou en doublon.

## Git et GitHub

- `main` est protégée : jamais de push direct, tout passe par une **pull request** relue et une CI verte.
- Une branche par ticket : `<type>/<numéro>-<sujet>`, par exemple `feat/12-dockerfile-api`.
- La PR référence son ticket (`Closes #12`) : le ticket se ferme tout seul à la fusion.
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/fr/) :
  `feat(ci): ajoute le scan Trivy`, `fix(compose): corrige le healthcheck`, `docs: ...`.
- Les décisions discutables (« pourquoi X plutôt que Y ? ») sont écrites dans un **ADR** (`docs/adr/` de paperasse-infra).

## Sécurité

- **Aucun secret dans Git**, même dans un dépôt privé : pas de mot de passe, jeton, clé, fichier `.env`.
  On fournit un `.env.example` avec des valeurs factices.
- **Moindre privilège** : chaque compte, jeton ou programme n'a que les droits dont il a besoin.
- Les conteneurs ne tournent **pas en root**.

## Versions

- **Toujours fixer ses versions** : Ubuntu-26.04 plutôt que « Ubuntu », une image `python:3.13-slim` plutôt que `latest`.
  Un environnement qui change tout seul finit par casser sans prévenir.
- Préférer les versions **LTS** (support à long terme) pour ce qui doit durer.

## Poste de travail

- Travailler dans le système de fichiers Linux (`~/projets`), pas dans `/mnt/c/...`.
- Taper les commandes dans le terminal plutôt que cliquer dans les interfaces, surtout au début :
  sur un serveur, il n'y a pas d'interface graphique.
- Une seule installation `apt` à la fois.

## Diagnostiquer un problème

1. **Lire le message d'erreur en entier** : il contient souvent la cause (ex. : l'adresse `npipe` révélait un client Windows).
2. **Vérifier que le service tourne** avant de chercher plus loin.
3. **Vérifier quel programme est réellement exécuté** : `command -v <outil>`.
4. **Lire les journaux** du service concerné.
5. **Noter la cause et la solution** dans le ticket et dans [Dépannage](04-depannage.md).
