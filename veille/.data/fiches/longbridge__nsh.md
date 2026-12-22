---
schema: 1
depot: longbridge/nsh
source_readme_sha: 986e75f6de13aa93
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# longbridge/nsh

> **Cadre d'interfaces natives** en Rust, écrit en TSX ou en Rust, sur mobile, bureau et web.

## Le problème
Développer la même application pour iOS, Android, les trois bureaux et le web multiplie les bases de code. Les solutions hybrides perdent le rendu natif.

## Ce que ça fait vraiment
Les applications s'écrivent en TSX, en TSX étendu par des crates Rust, ou entièrement en Rust.
Chaque plateforme dessine avec ses vues natives, le web en HTML, le terminal en cellules.
L'application garde son propre design grâce aux composants sans style de `nsh/base`.
Des modules TSX signés se chargent à l'exécution dans un bac à sable, y compris des écrans générés par IA.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples/gallery TSX"] --> BASE["crates/nsh-base"]
  EXR["examples/gallery-rs"] --> BASE
  BASE --> CORE["crates/nsh-core"]
  CORE --> AND["nsh-platform-android"]
  CORE --> MAC["nsh-platform-macos"]
  TEST["crates/nsh-testing"] --> CORE
```

## Essayer
```bash
curl -fsSL https://nsh.dev/install.sh | sh
nsh init my-app --template ts
nsh run my-app --target web
```

## Coût et pièges
Gratuit, mais la licence n'est pas identifiée par GitHub. Xcode est requis pour iOS, le SDK Android pour Android, Rust pour les modèles mixte et Rust. Le dépôt date d'octobre 2026.

## Ce que ce n'est pas
Ce n'est pas un habillage web dans un navigateur embarqué. Ce n'est pas non plus un kit de composants prêts à l'emploi : le style est à ta charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu veux faire afficher des écrans générés par un modèle, car le bac à sable et les skills pour agents visent cet usage, mais le projet est encore très jeune.

