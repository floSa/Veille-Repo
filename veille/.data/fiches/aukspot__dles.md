---
schema: 1
depot: aukspot/dles
source_readme_sha: 315d139e869ba2a4
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# aukspot/dles

> **Catalogue web** de plus de 700 jeux quotidiens inspirés de Wordle, avec favoris et catégories.

## Le problème
Les jeux quotidiens sont éparpillés sur des centaines de sites.
Difficile d'en trouver de nouveaux ou de garder ses habitudes.

## Ce que ça fait vraiment
Liste les jeux en 17 catégories, avec favoris, tirage aléatoire et masquage.
Les fiches yaml sont transformées par des scripts Python, affichées par une application SvelteKit et compilées en site statique.
Un worker Cloudflare gère les sondages.

## Comment c'est branché
```mermaid
flowchart TD
  DAT["data/dles yaml"] --> PY["src/python generate.py"]
  PY --> LIB["src/lib stores.js"]
  LIB --> RTE["src/routes"]
  CFG["svelte.config.js"] --> RTE
  RTE --> DOCS["docs build statique"]
  WK["workers/poll-api.js"] --> DOCS
```

## Essayer
```bash
npm install
npm run dev
npm run build
```

## Coût et pièges
Gratuit, sans compte. Licence GPL-3.0 à respecter en cas de reprise du code.
Le site utilise Umami et Google Analytics.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu : les jeux sont des sites externes listés.
La qualité et la disponibilité de chacun ne sont pas garanties.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un annuaire de divertissement ; seule la chaîne yaml vers site statique est une idée banale à retenir.

