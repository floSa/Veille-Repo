---
schema: 1
depot: zyronon/TypeWords
source_readme_sha: c9df466bfeb47db1
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# zyronon/TypeWords

> **Application web** pour apprendre le vocabulaire anglais en tapant mots et articles.

## Le problème
Mémoriser du vocabulaire par simple lecture est peu actif et s'oublie vite.

## Ce que ça fait vraiment
Modes suivi, dictée, auto-test et orthographe, avec prononciation et exemples.
Saisie d'articles phrase par phrase, avec import et traduction.
Les mots ratés alimentent un carnet de révision.
Les données restent locales ; les listes d'examens complètes sont réservées au site officiel.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.ts"] --> APP["App.vue"]
  APP --> RT["router.ts"]
  APP --> ST["src/stores"]
  APP --> PERS["IndexedDB ou localStorage"]
  APP --> DICT["public/dicts"]
  APP --> TR["API de traduction"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/zyronon/TypeWords.git
pnpm install
pnpm run dev
```

## Coût et pièges
Node requis. Sauvegarde manuelle pour changer d'appareil. Projet en début de développement.

## Ce que ce n'est pas
Pas une plateforme de cours, et les dictionnaires du site ne sont pas tous fournis avec le code.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est un entraînement linguistique personnel sans rapport avec la donnée ou l'IA.

