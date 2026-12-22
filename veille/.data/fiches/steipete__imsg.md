---
schema: 1
depot: steipete/imsg
source_readme_sha: 05e104a922fee9a1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# steipete/imsg

> **CLI macOS** pour lire, suivre et envoyer iMessage et SMS depuis scripts ou agents.

## Le problème
Messages n'offre pas d'interface programmable simple pour les scripts et les agents.

## Ce que ça fait vraiment
Lit la base `chat.db` en lecture seule et suit les nouveaux messages.
Envoie par automatisation AppleScript de Messages.app.
Sort du NDJSON et propose une API JSON-RPC sur l'entrée standard.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Script ou agent")) -.-> RPC["RPCServer.swift"]
  RPC --> ST["MessageStore.swift"]
  ST -.-> DB[("chat.db")]
  RPC --> SND["MessageSender.swift"]
  SND -.-> APP["Messages.app"]
  RPC --> BR["IMsgBridgeClient.swift"]
```

## Essayer
```bash
brew install steipete/tap/imsg
imsg chats --limit 3
imsg history --chat-id 42 --limit 10
```

## Coût et pièges
macOS 14 ou plus, accès complet au disque et droit d'automatisation.
Les fonctions avancées exigent de désactiver SIP et injectent un module dans Messages.

## Ce que ce n'est pas
La version Linux ne fait que lire une base copiée, sans envoi.
Ce n'est pas une API officielle d'Apple.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu branches un agent sur ta messagerie Mac, en restant sur les fonctions qui ne touchent pas à SIP.

