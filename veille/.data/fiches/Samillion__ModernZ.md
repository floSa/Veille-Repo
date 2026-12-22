---
schema: 1
depot: Samillion/ModernZ
source_readme_sha: 5d3b3e610b8c53f5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Samillion/ModernZ

> **Interface à l'écran** moderne pour le lecteur vidéo mpv, fork de ModernX.

## Le problème
L'interface d'origine de mpv est dépouillée et peu personnalisable.

## Ce que ça fait vraiment
Un script Lua remplace l'OSC : dispositions, thèmes, menus de pistes et de chapitres, mode visionneuse d'images.
Vignettes avec thumbfast et traductions JSON.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["modernz.conf"] --> LUA["modernz.lua"]
  ICO["modernz-icons.json"] --> LUA
  LOC["modernz-locale.json"] --> LUA
  OF["open-file.lua"] --> LUA
  PIP["pip_lite.lua"] --> LUA
```

## Essayer
Aucune commande : ajouter `osc=no` dans `mpv.conf`, puis copier `modernz.lua` dans `scripts` et la police dans `fonts`.

## Coût et pièges
Gratuit. Il faut mpv et désactiver l'OSC d'origine.

## Ce que ce n'est pas
Ce n'est pas un lecteur vidéo.
Aucun raccourci clavier n'est défini par défaut.

## Alternatives
dexeonify/ModernX : l'ancêtre direct.
zydezu/ModernX : autre fork qui s'appuie sur ModernZ.

## Pour toi
À ignorer pour la veille métier, car c'est un confort de lecteur vidéo.

