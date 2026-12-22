---
schema: 1
depot: gaozhangmin/aliyunpan
source_readme_sha: 0d0cb29409eb8654
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# gaozhangmin/aliyunpan

> **Lecteur et gestionnaire de médias unifiant clouds personnels, fichiers locaux et serveurs Jellyfin.**

## Le problème
Des médias dispersés entre plusieurs clouds et serveurs obligent à jongler entre applications.

## Ce que ça fait vraiment
Gère des fichiers sur de nombreux clouds, surtout chinois, plus WebDAV et dossiers locaux.
Lit vidéos, musique et livres avec métadonnées.
Fournit `clouddrive-cli`, aussi serveur MCP, avec dry-run pour les agents.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["tauri-app/src"] --> RUST["src-tauri"]
  SRC --> NAT["native host.mjs"]
  BIN["cli.mjs et mcp.mjs"] --> CORE["core authStore"]
  CORE --> PROV["providers"]
  SKILL["SKILL.md"] --> BIN
```

## Essayer
```bash
pnpm install
pnpm dev
pnpm run test:clouddrive-cli
```

## Coût et pièges
Base gratuite ; Pro pour l'IA intégrée, et coûts d'API tiers si tu branches ta clé. Node 22.12 au minimum.
`pnpm run build` incrémente automatiquement la version.

## Ce que ce n'est pas
Pas un service de stockage.
Les versions Apple de l'App Store sont un client différent de ce dépôt.

## Alternatives
liupan1890/aliyunpan : le projet d'origine.

## Pour toi
À ignorer sauf usage de ces clouds ; seul le CLI exposé en MCP avec dry-run vaut un coup d'oeil comme exemple d'outil pour agent.

