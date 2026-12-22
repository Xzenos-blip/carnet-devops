# shellcheck

## À quoi ça sert

Relire les scripts Bash et signaler les erreurs classiques **avant** qu'elles ne posent problème.
Utilisé sur le poste et dans la CI, pour vérifier chaque script à chaque pull request.

## Installation et usage

```bash
sudo apt install -y shellcheck
shellcheck scripts/mon-script.sh
```

## Exemple d'erreur détectée

```bash
rm -rf $DOSSIER/*
```

Si `$DOSSIER` est vide, la ligne devient `rm -rf /*` et efface tout le système.
shellcheck demande des guillemets et une protection :

```bash
rm -rf "${DOSSIER:?}"/*     # s'arrête avec une erreur si DOSSIER est vide
```

## Début de script recommandé

```bash
#!/usr/bin/env bash
set -euo pipefail
# -e : s'arrêter à la première erreur
# -u : erreur si une variable n'est pas définie
# -o pipefail : une erreur dans un enchaînement « a | b » est bien détectée
```

À mettre en pratique au ticket [#6](https://github.com/Xzenos-blip/paperasse-infra/issues/6).
