---
schema: 1
depot: thunderbird/thunderbird-android
source_readme_sha: 3862711ef1d7cd6a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# thunderbird/thunderbird-android

> **Client de messagerie** Android multi-comptes, issu de K-9 Mail.

## Le problème
Gérer plusieurs boîtes sur mobile sans exploitation de ses données.

## Ce que ça fait vraiment
Comptes multiples avec boîte unifiée ; protocoles IMAP, JMAP et POP3.
Code partagé entre Thunderbird et K-9 Mail, avec quelques fonctions activées selon l'application.

## Comment c'est branché
```mermaid
flowchart TD
  K9["app-k9mail"] --> COM["app-common"]
  TB["app-thunderbird"] --> COM
  COM --> FM["feature/mail"]
  FM --> BK["backend/"]
  BK --> ML["mail/protocols"]
  COM --> LEG["legacy/"]
```

## Essayer
Aucune commande documentée ; disponible sur Google Play, F-Droid et les releases GitHub.

## Coût et pièges
Gratuit. Un fork doit remplacer la configuration OAuth.

## Ce que ce n'est pas
Pas un service de courrier : il faut un compte existant.
Android seulement.

## Alternatives
K-9 Mail : même code, identité d'origine.

## Pour toi
À ignorer pour la veille : application mobile sans intérêt data.

