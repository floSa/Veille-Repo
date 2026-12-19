---
schema: 1
depot: franciscoBSalgueiro/en-croissant
source_readme_sha: 101d3253de1b4deb
ecrite_le: 2026-12-19
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# franciscoBSalgueiro/en-croissant

> Interface graphique d'échecs libre et multiplateforme pour analyser des parties et préparer des répertoires.

## Le problème
Analyser ses parties avec plusieurs moteurs, gérer de grandes bases et réviser ses ouvertures demande plusieurs outils séparés.

## Ce que ça fait vraiment
Importe tes parties de lichess.org et chess.com, analyse avec tout moteur UCI, gère des bases de millions de parties avec recherche de position, entraîne un répertoire en répétition espacée, installe moteurs et bases.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["lichess / chess.com"] --> B["En Croissant (Tauri)"]
  C["Moteurs UCI"] --> B
  B --> D["Bases de parties"]
  B --> E["Répertoire"]
```

## Essayer
```bash
git clone https://github.com/franciscoBSalgueiro/en-croissant
cd en-croissant
pnpm install
pnpm build
```
Résultat dans `src-tauri/target/release`.

## Coût et pièges
Gratuit. La compilation demande les prérequis Tauri et pnpm (donc Node, plus la chaîne Rust de Tauri). Licence GPL-3.0. 231 issues ouvertes. Le README fourni est court.

## Ce que ce n'est pas
Pas un moteur d'échecs : il en pilote. Pas un service en ligne.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : excellent logiciel d'échecs, mais sans rapport avec data, IA ou MLOps.

