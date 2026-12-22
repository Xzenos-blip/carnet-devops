# 2026-12-21 - Cadrage du projet

## Objectif

Définir comment acquérir une expérience DevOps vendable à des entreprises : quelles technologies,
quel projet, quelle méthode.

## Point de départ

Technologies déjà vues, il y a longtemps : Ansible, Docker, GitHub, GitLab, Terraform, Jenkins, Kubernetes,
AWS, Azure, CI/CD, VMware, Bash, PostgreSQL, Jira, Shinken, SSH, un peu de développement.

Contraintes : environ une heure par jour, budget d'environ 10 € par mois.

## Technologies visées pour un profil complet

| Domaine | À maîtriser |
|---|---|
| Fondamentaux | Linux, Bash, réseau (DNS, TLS, HTTP), Git, un peu de Python |
| Conteneurs | Docker, docker compose |
| CI/CD | GitHub Actions (GitLab CI en complément) |
| Infra as Code | Terraform, Ansible |
| Cloud | AWS |
| Orchestration | Kubernetes, Helm |
| GitOps | Argo CD |
| Observabilité | Prometheus, Grafana, Loki, OpenTelemetry |
| DevSecOps | Trivy, gestion des secrets, signature d'images |
| SRE | SLO, tests de charge, sauvegardes, postmortems |

Jenkins et Shinken ont été largement remplacés (GitHub Actions / GitLab CI, Prometheus).

## Décisions

### Cloud : AWS

- Le plus présent dans les offres d'emploi, notamment start-ups, scale-ups et télétravail.
- Azure est très présent dans les grands groupes et les ESN françaises : une passerelle Azure est prévue en fin de parcours.
- Le salaire dépend surtout de Kubernetes, Terraform, l'observabilité et la gestion de production,
  plus que du choix entre AWS et Azure.

### Hébergement : VPS avec k3s plutôt qu'EKS

Un Kubernetes managé AWS (EKS) coûte plus de 70 $/mois rien que pour son plan de contrôle.
Choix : la production sur un petit VPS avec **k3s** (Kubernetes léger), créé par Terraform et configuré par Ansible ;
AWS pour les services peu coûteux (S3, IAM, Route 53, Budgets) ; EKS en ateliers courts détruits juste après.
Décision écrite dans l'[ADR-0001](https://github.com/Xzenos-blip/paperasse-infra/blob/main/docs/adr/0001-cloud-et-hebergement.md).

### Application : Paperasse

Un assistant d'échéances du foyer (abonnements, garanties, papiers, rappels), utile au quotidien,
avec une architecture proche de l'entreprise : API, worker asynchrone, frontend, base PostgreSQL, stockage S3.

### Méthode

- Claude écrit le code applicatif ; **j'écris l'infrastructure**, Claude explique et relit.
- Travail comme en équipe : tickets, branches, pull requests, revues, ADR, runbooks.
- Chaque phase produit un livrable montrable.

## Ce qui a été mis en place

- Dépôts publics [paperasse-app](https://github.com/Xzenos-blip/paperasse-app) et
  [paperasse-infra](https://github.com/Xzenos-blip/paperasse-infra) (README, méthode de travail, ADR-0001).
- 5 jalons (mois 1 à 5-6) et 20 tickets pour le mois 1.
- [Tableau de suivi](https://github.com/users/Xzenos-blip/projects/1), rendu public pour le portfolio.
- Code initial de l'application en pull request
  ([paperasse-app#1](https://github.com/Xzenos-blip/paperasse-app/pull/1)), à relire et fusionner.

## À retenir

- Une page GitHub **privée** répond « introuvable » (404) quand on n'est pas connecté au bon compte,
  et non « accès refusé » : GitHub ne révèle pas l'existence des ressources privées.
