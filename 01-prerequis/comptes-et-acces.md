# Comptes et accès

Règle d'or : **aucun secret dans ce carnet ni dans un dépôt Git** (mot de passe, jeton, clé d'accès).
On note *comment* se connecter, jamais *avec quoi*.

## GitHub

- Compte : [Xzenos-blip](https://github.com/Xzenos-blip)
- Dépôts du projet : `paperasse-app`, `paperasse-infra`, `carnet-devops` (publics)
- Tableau de suivi : [Projects n°1](https://github.com/users/Xzenos-blip/projects/1) (public)
- Adresse e-mail des commits : l'adresse « noreply » fournie par GitHub, pour ne pas exposer son e-mail personnel
  (GitHub → Settings → Emails).

### GitHub CLI (`gh`)

Outil en ligne de commande pour piloter GitHub : dépôts, tickets, pull requests, tableaux.

```bash
gh auth login                    # se connecter (navigateur)
gh auth status                   # compte connecté et autorisations (« scopes »)
gh auth refresh -s project       # ajouter une autorisation, ici l'accès aux tableaux Projects
```

Les autorisations du jeton limitent ce que `gh` peut faire : sans le scope `project`,
impossible de créer ou lire un tableau. C'est le **principe du moindre privilège**.

### Clé SSH

À venir au ticket [#2](https://github.com/Xzenos-blip/paperasse-infra/issues/2).

## AWS

À venir au ticket [#8](https://github.com/Xzenos-blip/paperasse-infra/issues/8) :
compte sécurisé (MFA sur le compte root, utilisateur IAM Identity Center), alertes de budget à 5 € et 10 €.
