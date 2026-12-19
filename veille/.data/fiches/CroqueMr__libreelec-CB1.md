---
schema: 1
depot: CroqueMr/libreelec-CB1
source_readme_sha: 9d681b8ac6e0b8b3
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# CroqueMr/libreelec-CB1

> Build LibreELEC x86 avec Dolby Vision haute précision dans Kodi, pour home cinéma.

## Le problème
Kodi sur PC ne reconstruit pas fidèlement le Dolby Vision, notamment le FEL, ni sur écran HDR10.

## Ce que ça fait vraiment
Une image LibreELEC x86 qui lit Dolby Vision (profils 5, 7 MEL/FEL, 8.x, 10), HDR10, HDR10+, HLG et SDR, avec conversions entre formats, menus Blu-ray, Blu-ray 3D et mise à l'échelle neuronale CB1 NScale. CB1 Studio, dans le navigateur, règle les profils de tone mapping. Il faut une sortie HDMI native sur GPU Intel, AMD ou NVIDIA (expérimental).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Source vidéo"] --> B["Kodi + circuits CB1"]
  B --> C["GPU (HDMI natif)"]
  C --> D["TV ou projecteur"]
  E["CB1 Studio (navigateur)"] --> B
  F["CB1 NScale"] --> B
```

## Essayer
Aucune commande documentée : image à télécharger depuis les Releases, installation décrite dans la documentation liée.

## Coût et pièges
Gratuit. Matériel minimal cité : Ryzen 5 3500U ou Intel N100. Le HDMI doit sortir du GPU (pas de DisplayPort ni USB-C vers HDMI). Le bundle NScale est sous licence séparée et absent du dépôt source. Aucune licence déclarée.

## Ce que ce n'est pas
Pas un projet officiel de LibreELEC ni de Dolby. Pas un outil data. NVIDIA est marqué expérimental et non recommandé.

## Alternatives
Aucune alternative nommée dans le README (il compare ses sorties à celles des lecteurs AM6B+ et Dune).

## Pour toi
À ignorer : outil de lecture vidéo sans lien avec ton profil, et sans licence déclarée.

