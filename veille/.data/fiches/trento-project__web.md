---
schema: 1
depot: trento-project/web
source_readme_sha: df8e1bb17ddbd371
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# trento-project/web

> Interface web SUSE qui contrôle la configuration de clusters SAP HANA, pour administrateurs SAP.

## Le problème
Les erreurs de configuration des systèmes SAP à haute disponibilité (Pacemaker, Corosync, SBD) ne sont vues qu'à la panne.

## Ce que ça fait vraiment
Trento Web est le plan de contrôle : il reçoit les découvertes des agents installés sur chaque hôte, et Wanda exécute les contrôles de conformité aux bonnes pratiques SUSE. L'interface montre hôtes, clusters, systèmes SAP, bases HANA, catalogue de contrôles. Intégration Prometheus basique, alertes, API OpenAPI.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["config/config.exs"] --> core["lib/trento"]
  web["lib/trento_web"] --> core
  core --> repo["priv/repo"]
  fix["container_fixtures"] --> dock["docker-compose.yaml"]
  dock --> web
  e2e["test/e2e"] --> web
```

## Essayer
Aucune commande dans le README : il renvoie au guide d'installation SUSE, au dépôt Ansible (trento-project/ansible), aux charts Helm (trento-project/helm-charts) et au guide « hack on the Trento Web » pour le développement.

## Coût et pièges
Gratuit, GPL-3.0. Application Elixir/Phoenix qui s'appuie sur PostgreSQL, RabbitMQ, Keycloak, Prometheus, plus des agents et Wanda à déployer.

## Ce que ce n'est pas
Ce n'est pas un outil autonome : sans agents ni Wanda, il ne voit rien. Il ne sert qu'à SAP sur SUSE.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil d'exploitation SAP/SUSE, sans rapport avec le travail data / IA / MLOps.

