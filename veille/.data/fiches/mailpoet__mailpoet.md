---
schema: 1
depot: mailpoet/mailpoet
source_readme_sha: 75380a4fa82a8170
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [Docker, Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# mailpoet/mailpoet

> **Monorepo du plugin** WordPress de newsletters MailPoet, pour ceux qui le développent.

## Le problème
Développer un plugin d'e-mailing impose un WordPress, un catcher SMTP et des tests reproductibles.
Ce dépôt réunit le code et cet environnement.

## Ce que ça fait vraiment
Contient le cœur PHP dans `mailpoet/lib`, les gabarits et des paquets JS partagés.
Lance WordPress et Mailpit avec wp-env, et les tests avec `tests_env`.
Scripte le build de version, les contrôles de qualité et les migrations.

## Comment c'est branché
```mermaid
flowchart TD
  PNPM["pnpm-workspace.yaml"] --> PKG["packages/js"]
  PNPM --> LIB["mailpoet/lib"]
  LIB --> VIEWS["mailpoet/views"]
  WPENV[".wp-env.json"] --> LIB
  TENV["tests_env/docker"] --> TESTS["mailpoet/tests"]
  TESTS --> LIB
```

## Essayer
```bash
pnpm bootstrap
pnpm env:start
pnpm qa
```

## Coût et pièges
Docker Desktop, PHP, Node 24 et pnpm requis. Des secrets `.env` viennent d'un coffre interne.
Certains plugins de test sont privés ; le script tolère leur absence. Le README mentionne un module premium.

## Ce que ce n'est pas
Pas le guide d'installation du plugin : c'est l'environnement de développement.
Pas une licence claire : aucune déclarée au catalogue.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : outillage PHP et WordPress, utile seulement comme exemple de monorepo avec tests en conteneurs.

