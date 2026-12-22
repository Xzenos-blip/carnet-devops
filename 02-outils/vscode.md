# VS Code

## Connexion à Ubuntu

```bash
cd ~/projets/mon-projet && code .
```

En bas à gauche : **« WSL: Ubuntu-26.04 »**. Les fichiers, le terminal intégré et les extensions
travaillent alors dans Ubuntu. La première fois, VS Code installe un petit serveur dans Ubuntu.

## Extensions

| Extension | Éditeur | Rôle |
|---|---|---|
| WSL | Microsoft | Travailler dans Ubuntu |
| Docker (Container Tools) | Microsoft | Gérer conteneurs, images, volumes |
| YAML | Red Hat | Kubernetes, compose, CI |
| HashiCorp Terraform | HashiCorp | Terraform (extension officielle ; une seule extension Terraform) |

Pourquoi pas Docker DX ni GitHub Copilot : voir [poste de travail](../01-prerequis/poste-de-travail.md#5-vs-code).

## Raccourcis utiles

Liste complète : [Raccourcis](../08-raccourcis.md#vs-code).

| Touche | Effet |
|---|---|
| Ctrl + ù | Ouvrir / fermer le terminal intégré |
| Ctrl + P | Ouvrir un fichier par son nom |
| Ctrl + Maj + P | Palette de commandes |
| Ctrl + Maj + V | Aperçu d'un fichier Markdown |
| Ctrl + Maj + F | Chercher dans tout le projet |
