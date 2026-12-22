---
schema: 1
depot: RealKai42/qwerty-learner
source_readme_sha: 6dbc84d229ed520f
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# RealKai42/qwerty-learner

> **Application web** combinant mémorisation de vocabulaire anglais et entraînement à la frappe, pour développeurs.

## Le problème
On connaît les mots anglais mais on hésite en les tapant, faute de mémoire musculaire.

## Ce que ça fait vraiment
On tape chaque mot et on recommence après une erreur, avec phonétique, prononciation, mode dictée et statistiques.
Dictionnaires CET, GRE, TOEFL, vocabulaire de programmeur et API (JavaScript, Node, Java, Linux, C#).
Existe aussi en extension VSCode et en application de bureau via Tauri.

## Comment c'est branché
```mermaid
flowchart TD
  I["src/index.tsx"] --> P["src/pages"]
  P --> C["src/components"]
  P --> S["src/store"]
  P --> H["src/hooks"]
  P --> D["public/dicts"]
  H --> So["public/sounds"]
  T["src-tauri"] --> V["vite.config.ts"]
```

## Essayer
```bash
git clone https://github.com/RealKai42/qwerty-learner.git
cd qwerty-learner
yarn install
yarn start
```

## Coût et pièges
Gratuit en ligne. En local : Node, Git et Yarn. La prononciation utilise l'API ouverte de Youdao.
GPL-3.0 : toute redistribution modifiée reste en GPL.

## Ce que ce n'est pas
Pas un cours d'anglais complet ni une application à répétition espacée documentée.
Interface et documentation principalement en chinois.

## Alternatives
non documenté

## Pour toi
À surveiller : petit entraînement ludique à la frappe en anglais technique, sans lien direct avec la data.

