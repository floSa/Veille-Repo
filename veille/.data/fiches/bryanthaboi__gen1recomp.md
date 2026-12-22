---
schema: 1
depot: bryanthaboi/gen1recomp
source_readme_sha: 59861846208c8b48
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# bryanthaboi/gen1recomp

> Recréation native LÖVE2D de jeux Pokémon, alimentée par une ROM fournie par le joueur.

## Le problème
Rejouer ces jeux avec zoom, mods et jeu en ligne demande sinon un émulateur et ses limites.

## Ce que ça fait vraiment
Moteur et comportement des cartes écrits à la main en Lua, à partir des désassemblages pret.
Au premier lancement, la ROM est vérifiée par SHA-1, ses données sont décodées dans un cache privé, puis relâchées.
Audio synthétisé à l'exécution. Gen 2 encore en construction, jeux GBA en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  rom["ROM File"] --> imp["ROM Importer"]
  imp --> val["SHA-1 Validator"]
  imp --> dec["Game Data Decoder"]
  dec --> cache[("Generated Cache")]
  cache --> launch["Game Launcher"]
  launch --> eng["Game Engine"]
  eng --> ren["Game Renderer"]
```

## Essayer
Aucune commande documentée dans le README : télécharger la release, la lancer, fournir une ROM `.gb`, `.gbc` ou `.gba`.

## Coût et pièges
Gratuit, mais il faut posséder une ROM US canonique. Windows Defender peut signaler l'exécutable, faux positif selon l'auteur ; un site imitant le projet diffuse des publicités malveillantes.

## Ce que ce n'est pas
Ni un émulateur ni une recompilation d'assembleur, et aucune ROM n'est incluse.
La licence n'est pas identifiée et le statut vis-à-vis des ayants droit n'est pas documenté.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de jeu, avec un risque juridique et aucun apport data ou IA.

