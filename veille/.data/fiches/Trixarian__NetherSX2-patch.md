---
schema: 1
depot: Trixarian/NetherSX2-patch
source_readme_sha: b828074fd14a26cc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Trixarian/NetherSX2-patch

> **Version retouchée** d'un émulateur PS2 pour Android, destinée aux joueurs sur téléphone.

## Le problème
L'application d'origine contient de la publicité, des réglages masqués et des bases de jeux vieillissantes.

## Ce que ça fait vraiment
Poursuit NetherSX2 : retire les services publicitaires et corrige les notifications RetroAchievements.
Met à jour la base de jeux, les correctifs grand écran et la prise en charge des manettes.
D'après le code, les scripts décompilent l'APK, appliquent les correctifs, puis reconstruisent et re-signent.

## Comment c'est branché
```mermaid
flowchart TD
  EX["decomp/Extract.bat"] --> P1["patches/patch_ra_host.py"]
  EX --> P2["patches/patch_root_storage.py"]
  P1 --> HK["decomp/Hackify.bat"]
  P2 --> HK
  GC["gamedb-convert.py"] --> GI["GameIndex yaml"]
  HK --> PK["decomp/Pack.bat"]
  GI --> PK
```

## Essayer
Aucune commande documentée. Télécharger l'APK `NetherSX2-v2.1-4248.apk` et l'installer sur l'appareil.

## Coût et pièges
Gratuit. Les versions plus anciennes doivent être désinstallées : exporter d'abord sauvegardes et cartes mémoire.
Un BIOS PS2 et les jeux restent à fournir par le joueur.

## Ce que ce n'est pas
Ce n'est pas un émulateur écrit à partir de zéro : c'est une modification d'une application existante sans ses sources.
La licence Unlicense du dépôt ne dit rien des droits sur l'application modifiée.

## Alternatives
Aucune nommée dans le README comme remplacement, hormis AetherSX2, la base d'origine.

## Pour toi
À ignorer, car c'est un correctif d'émulateur de jeux sans rapport avec la data ou l'IA.

