# 07 - Glossaire

| Terme | Explication simple |
|---|---|
| **ADR** (Architecture Decision Record) | Note courte qui explique une décision technique : contexte, options, choix, conséquences |
| **API** | Interface qu'un programme expose pour que d'autres programmes l'utilisent (ici, en HTTP et JSON) |
| **CI / CD** | Intégration continue : vérifier automatiquement chaque modification (tests, lint, scans). Déploiement continu : livrer automatiquement ce qui est validé |
| **Client / daemon** | Le client envoie des ordres (commande `docker`) ; le daemon (moteur) est le service qui fait le travail en arrière-plan |
| **Conteneur** | Application emballée avec ses dépendances, lancée de façon isolée à partir d'une image |
| **Distribution** | Une variante de Linux : Ubuntu, Debian, Fedora... |
| **Docs as code** | Documentation écrite en texte (Markdown) et gérée dans Git comme du code |
| **GitOps** | L'état voulu de l'infrastructure est décrit dans Git ; un outil (Argo CD) l'applique automatiquement |
| **IaC** (Infrastructure as Code) | Décrire serveurs, réseaux et services dans des fichiers (Terraform) plutôt que les créer à la main |
| **Image** | Modèle figé à partir duquel on lance des conteneurs |
| **Jeton (token)** | Clé d'accès donnée à un programme, avec des autorisations limitées (« scopes ») |
| **LTS** | Long Term Support : version maintenue plusieurs années |
| **Moindre privilège** | Donner à chaque compte ou programme uniquement les droits nécessaires |
| **Pull request (PR)** | Proposition de modification, relue et vérifiée par la CI avant d'être fusionnée |
| **Runbook** | Procédure pas à pas pour une opération d'exploitation (sauvegarde, restauration, incident) |
| **Scope** | Autorisation précise d'un jeton (ex. : `repo`, `project`) |
| **Sonde (probe)** | Adresse que l'orchestrateur interroge pour savoir si une application est vivante ou prête |
| **SRE / SLO** | Site Reliability Engineering : exploiter avec des objectifs de fiabilité mesurés (SLO, ex. : 99,5 % de disponibilité) |
| **VPS** | Serveur virtuel loué chez un hébergeur |
| **WSL** | Windows Subsystem for Linux : un vrai Linux qui tourne à côté de Windows |
