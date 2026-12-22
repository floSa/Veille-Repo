---
schema: 1
depot: italomandara/CXPatcher
source_readme_sha: 1498e0834aebf49e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, archivé]
verdict: ignorer
---

# italomandara/CXPatcher

> **Patcheur macOS** qui met à jour les composants graphiques de CrossOver, pour joueurs sur Mac.

## Le problème
CrossOver embarque des versions de DXVK, MoltenVK ou D3DMetal parfois en retard, ce qui bloque des jeux.

## Ce que ça fait vraiment
Il remplace DXVK, D3DMetal (GPTK) et MoltenVK dans une copie de CrossOver, ou met à jour DXMT.
Il améliore la compatibilité Unreal Engine 4 et permet de régler les profils de couleur.
Il crée un dossier de bouteilles préfixé CXP et propose une restauration.

## Comment c'est branché
```mermaid
flowchart TD
  A["Crossover_patcherApp.swift"] --> CV["ContentView.swift"]
  CV --> AS["AppSelector.swift"]
  CV --> TG["Toggles DXVK et MoltenVK"]
  TG --> O["Options.swift"]
  AS --> U["Utils.swift"]
  U --> RES["Resources/lib"]
  RES --> CX["lib/wine/dxvk"]
  O --> CF["CrossOver.conf"]
```

## Essayer
Aucune commande documentée dans le README : téléchargement depuis la page Releases ou tap Homebrew dédié.

## Coût et pièges
Une licence CrossOver reste nécessaire. Le patch annule le support CodeWeavers et peut rendre l'application inutilisable. Dépôt archivé, successeur annoncé : Procyon.

## Ce que ce n'est pas
Pas un outil officiel ni un contournement de licence. Les jeux à anti-triche ou anti-altération ne fonctionnent pas.

## Alternatives
- Procyon : successeur annoncé par l'auteur.

## Pour toi
À ignorer : dépôt archivé, pour le jeu sur Mac, sans lien avec la data ou l'IA.

