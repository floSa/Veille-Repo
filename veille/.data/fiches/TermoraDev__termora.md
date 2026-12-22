---
schema: 1
depot: TermoraDev/termora
source_readme_sha: 41968c65c57393a5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# TermoraDev/termora

> Terminal et client SSH de bureau avec transferts SFTP, pour administrer des serveurs.

## Le problème
Gérer plusieurs serveurs oblige à jongler entre terminal, client SFTP et gestionnaire de clés.

## Ce que ça fait vraiment
Il réunit terminal, gestion d'hôtes en arborescence, clés, transfert X11 et fichiers SFTP avec copie directe entre serveurs. Il affiche informations système et usage des GPU Nvidia. Des plugins ajoutent S3, SMB, WebDAV et synchronisation des réglages.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> M["src/main"]
  C["plugins/common.gradle.kts"] --> S["plugins/sync"]
  C --> SM["plugins/smb"]
  S --> M
  SM --> M
```

## Essayer
```bash
brew install --cask termora
winget install termora
./gradlew :run
```

## Coût et pièges
Gratuit au téléchargement, sans licence détectée. La synchronisation envoie des réglages vers Gist ou WebDAV : vérifier ce qui part.

## Ce que ce n'est pas
Pas d'application mobile à ce jour. L'émulation XTerm n'est que partielle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : le suivi des GPU sur serveurs distants est utile, mais clarifiez la licence avant d'y confier des clés.

