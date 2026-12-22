---
schema: 1
depot: facebookexperimental/Recoil
source_readme_sha: 2e351fb32771c5e5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# facebookexperimental/Recoil

> **Gestion d'état pour React** à base d'atomes et de sélecteurs, pour développeurs front-end.

## Le problème
Partager de l'état entre composants React éloignés alourdit le code et provoque des rendus inutiles.

## Ce que ça fait vraiment
Atomes et sélecteurs s'enregistrent dans un graphe d'état que les hooks lisent depuis `RecoilRoot`. Des paquets ajoutent synchronisation, Relay et validation ; une extension de devtools inspecte l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  R["RecoilRoot"] --> ST["Recoil_State.js"]
  AT["Recoil_atom.js"] --> ST
  SE["Recoil_selector.js"] --> AT
  SE --> CA["LRUCache.js"]
  HK["Recoil_Hooks.js"] --> ST
  SY["recoil-sync"] --> AT
  RL["recoil-relay"] --> SE
```

## Essayer
```bash
npm install recoil
```

## Coût et pièges
Gratuit sous MIT. Dépôt archivé, dernier commit en janvier 2025 : plus de correctifs à attendre.

## Ce que ce n'est pas
Pas un choix pour un nouveau projet. Ce n'est pas non plus une bibliothèque hors React.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car le projet est archivé et concerne du front-end React.

