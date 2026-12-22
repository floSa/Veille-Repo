---
schema: 1
depot: signalapp/Signal-Android
source_readme_sha: 299c559094c6b111
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft, dépend d'un SaaS]
verdict: surveiller
---

# signalapp/Signal-Android

> **Client** Android officiel de la messagerie chiffrée Signal.

## Le problème
Les messageries courantes ne garantissent pas un chiffrement toujours actif.

## Ce que ça fait vraiment
Messages, médias et appels vocaux ou vidéo en HD sur connexion de données.
Inscription, sauvegarde, transfert d'appareil et synchronisation de stockage.
État local dans une base chiffrée.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainActivity.kt"] --> R["Registration"]
  M --> C["SignalCallManager"]
  M --> N["MessageService.kt"]
  C --> N
  N --> S["Service Signal"]
  A["ArchiveService.kt"] --> DB["SignalDatabase.kt"]
```

## Essayer
Aucune commande documentée : installation par le Play Store ou signal.org, bêta sur le lien d'inscription.

## Coût et pièges
Gratuit, AGPL-3.0. Réglementation du chiffrement à vérifier selon le pays.

## Ce que ce n'est pas
Pas le serveur ni un SDK de messagerie.
Le README ne détaille ni compilation ni architecture.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile comme application ; le code n'a d'intérêt que pour étudier un client chiffré réel.

