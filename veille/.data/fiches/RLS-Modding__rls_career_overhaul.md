---
schema: 1
depot: RLS-Modding/rls_career_overhaul
source_readme_sha: 5b319e12a340287d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# RLS-Modding/rls_career_overhaul

> **Mod de carrière pour BeamNG.drive, pour joueurs voulant métiers, courses et garage.**

## Le problème
Le mode carrière d'origine offre peu d'activités et de progression.

## Ce que ça fait vraiment
Remplace la carrière avec sa propre carte, ses sauvegardes et son économie.
Ajoute livraisons, taxi, police, courses, concessions, enchères et ateliers.
Importe une ancienne carrière en copie sans toucher à l'original.
La logique Lua lit des données JSON et alimente une interface Vue.

## Comment c'est branché
```mermaid
flowchart TD
  S["scripts modScript.lua"] --> LG["lua/ge"]
  LG --> LV["lua/vehicle"]
  LG --> GP["gameplay/overhaul"]
  GP --> LVL["levels/rls_west_coast"]
  LG --> MM["ui/modModules"]
  MM --> UI["ui/ui-vue"]
```

## Essayer
Aucune commande documentée. Télécharger `rls_career_overhaul_v2.8.0.zip` et le placer zippé dans le dossier `mods`.

## Coût et pièges
Nécessite le jeu BeamNG.drive, version 0.40.3 visée ; sauvegarder avant mise à jour.
Licence AGPL-3.0 avec permission additionnelle BeamNG ; certains fichiers gardent leur propre licence.

## Ce que ce n'est pas
Pas un produit officiel de BeamNG GmbH.
L'import des carrières sans mod d'origine n'est pas pris en charge.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : mod de jeu vidéo sans usage pour un travail data ou IA.

