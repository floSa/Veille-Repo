---
schema: 1
depot: hestiacp/hestiacp
source_readme_sha: e342200bc3d7a5b1
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# hestiacp/hestiacp

> **Panneau d'administration de serveur Linux** pour domaines web, courriel, DNS et bases.

## Le problème
Configurer à la main chaque service d'hébergement est long et source d'erreurs.

## Ce que ça fait vraiment
L'interface PHP appelle des scripts shell `v-` qui partagent des fonctions communes.
Gère Apache, NGINX, PHP, Bind, courriel, MariaDB ou PostgreSQL, certificats et pare-feu.
Une ligne de commande double l'interface.

## Comment c'est branché
```mermaid
flowchart TD
  W["web/index.php"] --> WS["web/src"]
  WS --> B["bin/v-*"]
  B --> F["func/*.sh"]
  I["hst-install.sh"] --> ID["install/deb"]
  I --> B
  T["test/ bats"] --> B
```

## Essayer
```bash
wget https://raw.githubusercontent.com/hestiacp/hestiacp/release/install/hst-install.sh
bash hst-install.sh
bash hst-install.sh -h
```

## Coût et pièges
Exige root et un système neuf ; il faut connaître l'administration Linux. La marque et le logo sont encadrés.

## Ce que ce n'est pas
Pas à installer sur un serveur déjà en service, ni un orchestrateur de conteneurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pour héberger des sites classiques seulement ; il n'apporte rien au déploiement de modèles.

