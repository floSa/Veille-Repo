---
schema: 1
depot: exyte/Chat
source_readme_sha: c31cf777372be33a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# exyte/Chat

> **Composant SwiftUI** d'interface de messagerie, pour développeurs d'applications iOS.

## Le problème
Construire bulles, saisie, médias, audio et menus d'une messagerie demande beaucoup de travail répétitif.

## Ce que ça fait vraiment
Affiche des messages paginés, texte markdown, photos, vidéos, audio, documents, positions, réactions et réponses. L'interface est personnalisable. La fonction d'envoi appelle ta closure : le réseau reste à ta charge.

## Comment c'est branché
```mermaid
flowchart TD
  A["Package.swift"] --> B["Sources/ExyteChat"]
  C["ChatExample"] --> B
  D["ChatFirestoreExample"] --> B
  E["ExyteChatTests"] --> B
```

## Essayer
Aucune commande shell. L'usage minimal est `ChatView(messages: messages) { draft in ... }`.

## Coût et pièges
Swift Package sur iOS. La version 3 renomme plusieurs options, à migrer. La position en direct ne se propage aux autres que si ton code la transmet.

## Ce que ce n'est pas
Pas un service de messagerie : ni serveur, ni stockage, ni synchronisation.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : composant mobile, utile seulement pour habiller un assistant conversationnel sur iOS.

