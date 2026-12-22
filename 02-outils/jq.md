# jq

## À quoi ça sert

Lire, filtrer et transformer du **JSON** en ligne de commande. Beaucoup d'outils répondent en JSON
(API, AWS CLI, `kubectl`, `docker inspect`, `gh`) : jq permet d'en extraire seulement ce qui compte.
Très utilisé dans les scripts et les pipelines CI.

## Installation

```bash
sudo apt install -y jq
```

## Exemples

```bash
# Tout afficher, joliment indenté et coloré
curl -s localhost:8000/api/resume | jq .

# Le nom de chaque échéance de Paperasse
curl -s localhost:8000/api/echeances | jq '.[].nom'

# Sans guillemets (pour réutiliser dans un script)
curl -s localhost:8000/api/echeances | jq -r '.[].nom'

# Filtrer : seulement les abonnements
curl -s localhost:8000/api/echeances | jq '.[] | select(.categorie == "abonnement")'

# Plus tard avec AWS : les adresses IP publiques des serveurs
aws ec2 describe-instances | jq -r '.Reservations[].Instances[].PublicIpAddress'
```

## Mémo de syntaxe

| Filtre | Effet |
|---|---|
| `.` | Tout le document |
| `.champ` | Un champ |
| `.[]` | Chaque élément d'une liste |
| `.[0]` | Le premier élément |
| `select(condition)` | Garder ce qui respecte la condition |
| `length` | Taille d'une liste |
| `-r` (option) | Texte brut, sans guillemets |
