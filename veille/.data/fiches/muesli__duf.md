---
schema: 1
depot: muesli/duf
source_readme_sha: e183257f8f3d66eb
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: adopter
---

# muesli/duf

> **Affichage de l'espace disque** en tableaux lisibles, pour le terminal, multiplateforme.

## Le problème
La sortie de `df` mélange disques réels et pseudo-systèmes, et se lit mal.

## Ce que ça fait vraiment
Il groupe les systèmes de fichiers et colore selon l'espace restant.
Filtres par type, point de montage et colonnes, tri au choix.
Sortie JSON pour scripts.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.go"] --> FL["filesystems_linux.go"]
  MN --> ML["mounts_linux.go"]
  MD["mounts_darwin.go"] --> MN
  MN --> GR["groups.go"]
  GR --> TB["table.go"]
  TM["themes.go"] --> SY["style.go"]
  SY --> TB
```

## Essayer
```bash
apt install duf
duf
duf --json
```

## Coût et pièges
Gratuit. La version `apt` suppose Ubuntu 22.04 ou Debian 12 ; la compilation demande Go 1.23.

## Ce que ce n'est pas
Il ne dit pas quels fichiers prennent la place.
Pas un outil de supervision.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Adopter : petit confort sur les machines d'entraînement, où les disques se remplissent de modèles et de caches.

