---
schema: 1
depot: awesomeWM/awesome
source_readme_sha: 5f26e62456bf27c5
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# awesomeWM/awesome

> **Un gestionnaire de fenêtres X11** configurable en Lua, pour utilisateurs avancés de Linux.

## Le problème
Les environnements de bureau laissent peu de contrôle sur le placement des fenêtres.

## Ce que ça fait vraiment
Un cœur en C traite les événements X11 et expose clients et boutons à Lua.
Les bibliothèques de `lib/` gèrent placement, widgets et notifications, configurés par `awesomerc.lua`.
Le README ne contient qu'un renvoi vers un fichier de documentation.

## Comment c'est branché
```mermaid
flowchart TD
  main["awesome.c"] --> ev["event.c"]
  main --> lua["luaa.c"]
  ev --> client["objects/client.c"]
  lua --> client
  rc["awesomerc.lua"] --> awful["lib/awful"]
  awful --> wibox["lib/wibox"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, GPL-2.0 ; demande X11 et du temps pour écrire sa configuration.

## Ce que ce n'est pas
Ce n'est pas un compositeur Wayland ni un environnement de bureau complet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : confort de poste de travail Linux, sans rapport avec la data, et peu pertinent sous WSL.

