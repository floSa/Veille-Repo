---
schema: 1
depot: PhilippC/keepass2android
source_readme_sha: 07937738258c0f7c
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# PhilippC/keepass2android

> **Gestionnaire de mots de passe Android** compatible KeePass 2.x, avec synchronisation du coffre.

## Le problème
Un coffre KeePass créé sur PC reste inutilisable sur le téléphone, ou doit être recopié à la main.

## Ce que ça fait vraiment
Stocke mots de passe et données sensibles dans un fichier protégé par une clé forte, compatible KeePass 2.x et KeePassXC. Synchronise par les options cloud intégrées ou des applications tierces. Une variante « Offline » existe et des greffons étendent l'application.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/keepass2android-app"] --> BL["src/Kp2aBusinessLogic"]
  BL --> LIB["src/KeePassLib2Android"]
  BL --> JFS["src/JavaFileStorageBindings"]
  JFS --> JAVA["src/java stockage cloud"]
  SLN["src/KeePass.sln"] --> APP
  MK["Makefile"] --> SLN
```

## Essayer
Aucune commande documentée : installation depuis Google Play, versions bêta par le canal de test.

## Coût et pièges
Gratuit, dons facultatifs. Sans la clé maîtresse, le coffre est perdu. Plus de 1 000 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un service hébergé : c'est toi qui gères le fichier et sa synchronisation. Aucune garantie, usage à tes risques.

## Alternatives
Aucune nommée comme remplaçante ; KeePassXC est cité comme compatible sur PC.

## Pour toi
Pertinent si tu utilises déjà KeePass : c'est de l'hygiène de secrets personnels, pas un outil de projet.

