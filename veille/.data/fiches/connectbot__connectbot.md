---
schema: 1
depot: connectbot/connectbot
source_readme_sha: e45caf26f5cf29d6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# connectbot/connectbot

> Client SSH pour Android, pour se connecter à des serveurs distants de façon chiffrée.

## Le problème
Depuis un téléphone, intervenir sur un serveur demande un client SSH fiable.
Sans lui, il faut attendre de retrouver un poste.

## Ce que ça fait vraiment
Ouvre des sessions shell distantes dans un émulateur de terminal maintenu par le même auteur.
S'appuie sur des bibliothèques Kotlin pour SSH (authentification, SFTP, redirection de ports) et Telnet.
Gère les clés de sécurité via des modules CTAP2 et intègre un module mosh.
Deux variantes : `google` avec Google Play Services, `oss` qui embarque le fournisseur cryptographique.

## Comment c'est branché
```mermaid
flowchart TD
  AS["app/src"] --> SCH["app/schemas"]
  AS --> CM["app/CMakeLists.txt"]
  AS --> C2A["ctap2-android"]
  C2A --> C2["ctap2"]
  AS --> MO["mosh"]
  BL["build-logic"] --> AS
```

## Essayer
```bash
./gradlew build
```

## Coût et pièges
Gratuit. La compilation demande le SDK Android (`ANDROID_SDK_HOME`).
Après une mise à jour par Google Play, on ne peut plus revenir aux APK GitHub à cause de la rotation de clé.

## Ce que ce n'est pas
Ce n'est pas un client pour ordinateur ni un serveur SSH.
La branche `main` développe la 1.12, en alpha ; les correctifs vont sur la 1.11.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder sous la main pour surveiller un entraînement ou un serveur depuis Android, sans intérêt au-delà.

