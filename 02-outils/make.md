# make

## À quoi ça sert

À l'origine, un outil de compilation. En DevOps, on s'en sert surtout comme d'un **menu de commandes**
du projet, écrit dans un fichier `Makefile` à la racine du dépôt. On tape `make test` au lieu de retenir
les options de chaque outil, et un nouveau venu voit tout de suite comment manipuler le projet.

## Installation

```bash
sudo apt install -y make
```

## Exemple

```makefile
.PHONY: test up down plan

test:            ## Lancer les tests
	pytest

up:              ## Démarrer la pile en local
	docker compose up -d

down:
	docker compose down

plan:            ## Voir ce que Terraform va changer
	terraform -chdir=terraform plan
```

```bash
make test
make up
```

## Pièges

- Les lignes de commande sous une cible commencent par une **tabulation**, pas des espaces
  (sinon : « missing separator »).
- `.PHONY` indique que la cible n'est pas un fichier : sans lui, un fichier nommé `test` empêcherait `make test`.
