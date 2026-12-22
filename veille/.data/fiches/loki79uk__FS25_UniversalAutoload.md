---
schema: 1
depot: loki79uk/FS25_UniversalAutoload
source_readme_sha: f3237aa7e88872f6
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# loki79uk/FS25_UniversalAutoload

> **Mod Farming Simulator 25** qui charge automatiquement palettes, balles et grumes sur les remorques.

## Le problème
Charger à la main palettes et balles dans le jeu est long.
Chaque remorque a une zone de chargement différente.

## Ce que ça fait vraiment
Il prend en charge par défaut palettes, big-bags et balles, et détecte la zone de chargement en magasin.
Une interface permet de l'ajuster avant achat.
En multijoueur, la configuration est enregistrée sur le serveur uniquement.

## Comment c'est branché
```mermaid
flowchart TD
  MD["modDesc.xml"] --> INS["UniversalAutoloadInstaller.lua"]
  INS --> TR["UniversalAutoloadTriggers.i3d"]
  INS --> EV["events"]
  CORE["UniversalAutoload.lua"] --> BB["scripts/BoundingBox.lua"]
  CORE --> TR
  EV --> CFG["UniversalAutoloadDefaults.xml"]
```

## Essayer
Aucune commande documentée : installer depuis ModHub ou les releases GitHub.

## Coût et pièges
Il faut le jeu.
Les remorques déjà présentes dans une sauvegarde exigent un réglage en magasin ou un rachat, puis un redémarrage.

## Ce que ce n'est pas
Ce n'est pas un logiciel autonome.
Aucune licence déclarée : réutilisation du code non autorisée par défaut.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : mod de jeu sans lien avec la data ou le MLOps.

