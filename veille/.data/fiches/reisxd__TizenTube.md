---
schema: 1
depot: reisxd/TizenTube
source_readme_sha: cd68eb6c75720899
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# reisxd/TizenTube

> **Module pour TV Samsung** qui retire les publicités de YouTube et ajoute SponsorBlock.

## Le problème
L'application YouTube des téléviseurs affiche publicités et segments sponsorisés.

## Ce que ça fait vraiment
Un script injecté (`mods/userScript.js`) bloque les pubs, saute les sponsors, règle la vitesse et ajoute DeArrow et l'image incrustée.
Fonctionne via TizenBrew ou en application autonome.

## Comment c'est branché
```mermaid
flowchart TD
  S["service.js"] --> U["mods/userScript.js"]
  I["injector.js"] --> U
  U --> C["config.js"]
  U --> F["features/adblock.js"]
  U --> UI["ui/ui.js"]
  F --> P["utils/Player.js"]
```

## Essayer
Aucune commande documentée dans le README : suivre le guide d'installation.

## Coût et pièges
Le blocage de publicités peut contrevenir aux conditions de YouTube.
Une mise à jour de YouTube ou du téléviseur peut casser le module.

## Ce que ce n'est pas
Ce n'est pas une application pour Android TV.

## Alternatives
- TizenTube Cobalt : la variante pour Android TV.

## Pour toi
À ignorer : confort de salon sans rapport avec la data ou l'IA.

