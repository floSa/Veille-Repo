---
schema: 1
depot: MrJackSpade/SuperMetroidDecomp
source_readme_sha: 4625da21fb77774f
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# MrJackSpade/SuperMetroidDecomp

> Réécriture de Super Metroid sous Godot, jouable sur Windows, Linux et Android, avec ta propre ROM.

## Le problème
Le jeu d'origine est limité à la console ou à l'émulation, sans écran large ni options modernes.

## Ce que ça fait vraiment
Un jeu Godot écrit de zéro qui reproduit l'original image par image, validé par des enregistrements de parties. Aucun élément du jeu n'est livré : un extracteur crée images, sons et données depuis ta ROM NTSC v1.0. Il ajoute écran large, éclairage dynamique, un menu de mods, un randomiseur, trois styles de commandes et des traductions.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["Ta ROM Super Metroid"] --> B["extractor/"]
  B --> C["Assets en formats ouverts"]
  C --> D["godot/ Rebirth"]
  D --> E["Mods"]
```

## Essayer
```bash
tar -xzf SuperMetroid-Rebirth-linux-x86_64.tar.gz
git config lfs.fetchexclude ""
git lfs pull
```

## Coût et pièges
Gratuit, mais ROM à fournir toi-même. Aucune licence déclarée : droits de réutilisation du code flous. Fixtures de test dans Git LFS.

## Ce que ce n'est pas
Pas un jeu livré clés en main : il faut une ROM précise, les autres versions et les ROM patchées ne sont pas supportées. Dépôt créé la veille du catalogue.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : projet de jeu rétro sans rapport avec ton métier, et sans licence claire.

