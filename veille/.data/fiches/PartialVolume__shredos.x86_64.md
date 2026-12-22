---
schema: 1
depot: PartialVolume/shredos.x86_64
source_readme_sha: 7d8bd0c95db4544f
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# PartialVolume/shredos.x86_64

> **Petit système amorçable qui efface définitivement des disques avec nwipe.**

## Le problème
Recycler ou revendre une machine exige un effacement fiable et traçable.

## Ce que ça fait vraiment
Il démarre directement dans l'interface de nwipe, sur PC, serveurs et Mac Intel.
Plusieurs méthodes d'effacement, plusieurs disques en parallèle.
Certificats PDF et journaux ; modes autonuke, PXE et sans écran.

## Comment c'est branché
```mermaid
flowchart TD
  BM["Support de démarrage"] --> OS["Boot ShredOS"]
  OS --> NW["Interface nwipe"]
  NW --> DR["Disques détectés"]
  NW --> SEL["Choix d'effacement"]
  SEL --> ER["Effacement"]
  ER --> REP["Certificats PDF et journaux"]
```

## Essayer
```bash
sudo dd if=shredos.img of=/dev/sdX bs=4M status=progress conv=fsync
```

## Coût et pièges
L'effacement est irréversible : vérifier chaque disque choisi.
Se tromper de périphérique avec dd écrase un autre disque.

## Ce que ce n'est pas
Pas un outil de récupération ni d'effacement sélectif de fichiers. L'effacement firmware des SSD passe par hdparm ou nvme-cli.

## Alternatives
Le README cite DBAN, abandonné depuis 2015, comme prédécesseur.

## Pour toi
À garder pour décommissionner une machine ayant hébergé des données sensibles.

