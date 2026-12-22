---
schema: 1
depot: IceWhaleTech/ZimaOS
source_readme_sha: d103923efb1a3b09
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# IceWhaleTech/ZimaOS

> **Système NAS** issu de CasaOS, distribué en images pour matériel Zima et PC x86-64 UEFI.

## Le problème
Monter un serveur domestique avec mises à jour fiables demande de l'assemblage.
CasaOS s'installe sur un système existant ; ZimaOS livre l'ensemble.

## Ce que ça fait vraiment
Système construit avec Buildroot, avec mises à jour OTA et hors ligne et gestion des disques.
Ce dépôt ne contient pas le code du système : il sert à distribuer images et mises à jour.
Les fichiers `rauc.txt` pointent vers les versions.
`release-note/` regroupe les notes traduites dans une vingtaine de langues.

## Comment c'est branché
```mermaid
flowchart TD
  RM["README.md"] --> RAUC["rauc.txt"]
  RAUC --> PUB["public-test/rauc.txt"]
  FIX["zimaos-fix.sh"] --> RAUC
  RAUC --> N144["release-note/1.4.4/"]
  RAUC --> N150["release-note/1.5.0-beta1/"]
```

## Essayer
```bash
# Aucune commande : télécharger zimaos_XXXXX_installer.img dans Releases,
# l'écrire sur une clé avec Balena Etcher, puis démarrer en UEFI.
```

## Coût et pièges
L'installation efface le disque choisi ; UEFI requis et Secure Boot désactivé.
Aucune licence déclarée dans le dépôt.

## Ce que ce n'est pas
Pas le code source de ZimaOS : ce dépôt publie des images d'évaluation.
Les discussions se font sur le forum, pas ici.

## Alternatives
- CasaOS : la base d'origine, si tu veux garder ton propre système.

## Pour toi
Ignorer pour le métier : un OS de NAS opaque et sans licence n'apprend rien en data, même s'il peut servir à un homelab.

