---
schema: 1
depot: ssut/payload-dumper-go
source_readme_sha: 6867aab9c67559cf
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ssut/payload-dumper-go

> **Extrait les partitions des mises à jour OTA Android**, pour développeurs et bidouilleurs de firmware.

## Le problème
Les mises à jour Android arrivent dans un `payload.bin` qu'on n'ouvre pas avec les outils courants.

## Ce que ça fait vraiment
Extrait les partitions en parallèle depuis un `payload.bin` ou un zip.
Gère les mises à jour incrémentales et vérifie les sha256.
Utilisable comme bibliothèque Go.

## Comment c'est branché
```mermaid
flowchart TD
  R["cmd/root.go"] --> IN["input.go"]
  IN --> HD["payload.go"]
  HD --> EX["extract.go"]
  EX --> DE["decompress.go"]
  EX --> BS["bspatch.go"]
  EX --> VY["verity.go"]
```

## Essayer
```bash
brew install payload-dumper-go
payload-dumper-go /path/to/payload.bin
payload-dumper-go -old base_images -o new_images incremental_ota.zip
```

## Coût et pièges
`xz` doit être installé, SSD conseillé. Les opérations `PUFFDIFF`, `ZUCCHINI` et `LZ4DIFF` ne sont pas gérées.

## Ce que ce n'est pas
Pas un outil de flash ni de root : il extrait seulement des images.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf analyse de firmware Android : hors du champ data et MLOps.

