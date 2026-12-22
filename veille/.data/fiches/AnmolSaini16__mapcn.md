---
schema: 1
depot: AnmolSaini16/mapcn
source_readme_sha: 81a92d0748b5d0f4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# AnmolSaini16/mapcn

> **Composants de carte React** sur MapLibre GL et Tailwind, dans le style shadcn/ui.

## Le problème
Intégrer une carte propre dans une application React demande de câbler MapLibre, thèmes et contrôles.

## Ce que ça fait vraiment
Fournit carte, marqueurs, popups, tracés et contrôles composables, avec thème clair et sombre.
Des blocs prêts à l'emploi, comme un localisateur de magasins, sont distribués par registre shadcn.
Le fond de carte par défaut est CARTO avec des données OpenStreetMap.
Un skill apprend à un agent de code à s'en servir.

## Comment c'est branché
```mermaid
flowchart TD
  MP["registry/map.tsx"] --> BL["blocks"]
  MP --> RJ["registry.json"]
  RJ --> PR["public/r/map.json"]
  MP --> DOC["app/docs"]
  BS["build-skill.ts"] --> SK["SKILL.md"]
```

## Essayer
```bash
npx skills add AnmolSaini16/mapcn
```
Cette commande installe le skill d'agent ; celle des composants n'est pas dans le README extrait.

## Coût et pièges
CARTO est gratuit jusqu'à 1 million de tuiles par mois en usage commercial, 5 millions sinon, avec attribution.
Des clés d'API sont requises pour les fonds raster et pourraient le devenir pour le vectoriel.

## Ce que ce n'est pas
Pas un SIG ni un moteur de cartes : MapLibre fait le rendu.
La gratuité du code ne couvre pas les tuiles.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour habiller une démo géographique en React ; configure ton propre fond avant la production.

