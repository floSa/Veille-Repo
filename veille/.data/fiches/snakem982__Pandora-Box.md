---
schema: 1
depot: snakem982/Pandora-Box
source_readme_sha: 39d67c76e27d431d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# snakem982/Pandora-Box

> **Un client de bureau pour le noyau proxy Mihomo.**

## Le problème
Configurer Mihomo à la main et gérer des abonnements proxy est fastidieux.

## Ce que ça fait vraiment
Interface Vue dans Electron, adossée à un backend Go.
Gère plusieurs protocoles, groupe les règles automatiquement et propose un mode TUN.
Convertit les abonnements proxy.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.ts"] --> V["src/views"]
  V --> A["src/api/index.ts"]
  A --> API["src-go/api/api.go"]
  API --> CORE["src-go/pandora/core.go"]
  E["src-electron/admin.ts"] --> G["src-go/main.go"]
  G --> API
```

## Essayer
```bash
npm install
npm run package
npm run make
npm run start
```

## Coût et pièges
Il faut ses propres serveurs ou abonnements. Compiler demande Node 22.17+ et Go 1.24+.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de VPN ni de serveurs proxy.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer au travail, car un proxy en mode TUN sur un poste professionnel pose un problème de politique réseau.

