---
schema: 1
depot: libssh2/libssh2
source_readme_sha: aba4be34e1cfe0ab
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# libssh2/libssh2

> **Bibliothèque C** côté client du protocole SSH2, pour développeurs d'applications.

## Le problème
Implémenter SSH, SCP ou SFTP soi-même est complexe et risqué.

## Ce que ça fait vraiment
D'après le code, elle gère négociation de clés, authentification, canaux, SCP et SFTP.
Les paquets sont chiffrés par un backend OpenSSL, mbedTLS ou WinCNG.
La licence est BSD révisée.

## Comment c'est branché
```mermaid
flowchart TD
  H["include/libssh2.h"] --> S["src/session.c"]
  S --> K["src/kex.c"]
  K --> T["src/transport.c"]
  S --> A["src/userauth.c"]
  S --> C["src/channel.c"]
  C --> F["src/sftp.c"]
  T --> O["src/openssl.c"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides autotools et CMake.

## Coût et pièges
Gratuit ; un compilateur C et une bibliothèque de chiffrement sont nécessaires. Le README n'explique pas l'usage.

## Ce que ce n'est pas
Pas un serveur SSH ni un outil en ligne de commande : une bibliothèque à intégrer.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Brique indirecte de tes outils de transfert ; à suivre pour ses correctifs de sécurité plutôt qu'à utiliser directement, Python ayant ses propres enveloppes.

