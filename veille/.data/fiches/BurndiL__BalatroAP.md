---
schema: 1
depot: BurndiL/BalatroAP
source_readme_sha: f7703bd8699f01b5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# BurndiL/BalatroAP

> **Mod Balatro** qui le relie à Archipelago, pour parties multi-jeux avec objets mélangés.

## Le problème
Balatro ne sait pas participer à un Multi World Archipelago.

## Ce que ça fait vraiment
Verrouille jokers, bons, paquets et consommables, débloqués par les objets reçus.
Les checks sont des boss battus selon deck et stake, plus des achats en boutique.
Ajoute bonus et pièges réglables en YAML.

## Comment c'est branché
```mermaid
flowchart TD
  L["lovely.toml"] --> AP["ap_connection.lua"]
  AP --> LIB["lua-apclientpp"]
  AP --> R["randomizer.lua"]
  R --> ST["stake.lua"]
  AP --> UI["UIdefinitions.lua"]
  UI --> LOC["localization"]
```

## Essayer
Aucune commande d'installation : on copie `BalatroAP.zip` dans le dossier Mods. Sous Proton, si nécessaire :
```bash
export PROTON_VERSION='Proton Experimental'
```

## Coût et pièges
Version Steam de Balatro, Steamodded et Lovely requis.
Sauvegarder ses parties avant.

## Ce que ce n'est pas
Pas un multijoueur autonome : il faut un serveur et une partie Archipelago.

## Alternatives
Non documenté.

## Pour toi
À ignorer : mod de jeu, sans lien avec la data ou l'IA.

