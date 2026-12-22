---
schema: 1
depot: jaywcjlove/quick-rss
source_readme_sha: 0c31bfdc49028e42
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# jaywcjlove/quick-rss

> **Lecteur RSS** macOS et iOS avec serveur MCP local pour interroger ses abonnements.

## Le problème
Suivre de nombreux blogs disperse la veille, et les assistants IA n'ont pas accès à ces flux.

## Ce que ça fait vraiment
Regroupe des flux et règle les notifications.
Depuis la v2.8.0, expose abonnements et articles à des clients MCP comme Claude Desktop, Cursor ou Grok.
Le dépôt ne contient pas le code de l'application, seulement sa documentation et ses flux publiés.

## Comment c'est branché
Le diagramme décrit la publication des flux, pas l'application.
```mermaid
flowchart TD
  IS["docs/issue"] --> WK["feeds/rss"]
  WK --> FJ["feeds/feed.json"]
  FJ --> FX["feeds/feed.xml"]
  FJ --> OP["feeds/opml.xml"]
  FF["feed_favorites.md"] --> OP
```

## Essayer
```bash
grok mcp add --transport http quickrss "http://127.0.0.1:8745/mcp?token=<TOKEN>"
grok mcp doctor quickrss
```

## Coût et pièges
macOS 14 ou iOS 17 minimum. Le tarif n'est pas documenté dans le README. Le jeton MCP ne doit être donné qu'à des clients de confiance.

## Ce que ce n'est pas
Pas un logiciel open source vérifiable : le code n'est pas là. Le serveur MCP n'accède qu'aux données présentes dans l'application.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : le MCP sur tes flux peut alimenter une veille assistée, mais le code reste fermé.

