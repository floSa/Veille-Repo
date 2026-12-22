---
schema: 1
depot: tinygo-org/stm32-svd
source_readme_sha: 310e0a96bf28ef1b
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# tinygo-org/stm32-svd

> **Fichiers SVD corrigés** des microcontrôleurs STM32, pour générer les accès aux registres.

## Le problème
Les SVD d'origine de STMicroelectronics contiennent des erreurs et des lacunes.

## Ce que ça fait vraiment
Publie des SVD issus de stm32-rs. `patch.go` préserve certains accès 32 bits, puis le Makefile appelle svdtools. Les fichiers servent à générer l'accès aux registres dans divers langages, notamment TinyGo.

## Comment c'est branché
```mermaid
flowchart TD
  SUB["stm32-rs"] --> PATCH["patch.go"]
  PATCH --> MK["Makefile"]
  MK --> TOOL["svdtools"]
  TOOL --> F4["svd/stm32f407.svd"]
  TOOL --> H7["svd/stm32h743.svd"]
```

## Essayer
```bash
cargo install svdtools --version 0.5.0
git submodule update --init
go run patch.go
make
```
Ces commandes servent à régénérer ; les fichiers s'utilisent tels quels.

## Coût et pièges
Régénérer demande Rust, Go et Git. Ne pas modifier les SVD à la main.

## Ce que ce n'est pas
Ce n'est ni un pilote ni une bibliothèque embarquée : seulement des descriptions de registres.

## Alternatives
- stm32-rs : source amont, à préférer si tu travailles en Rust.

## Pour toi
À ignorer : donnée spécialisée de microcontrôleurs, sans usage en data, IA ou MLOps.

