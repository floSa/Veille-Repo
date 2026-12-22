---
schema: 1
depot: X11Libre/xserver
source_readme_sha: aa8d0946956b46e7
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# X11Libre/xserver

> **Serveur d'affichage X11** maintenu par une communauté, pour Linux, BSD et autres systèmes.

## Le problème
Les utilisateurs d'X11 veulent des correctifs et des évolutions non publiés par X.Org.

## Ce que ça fait vraiment
Serveur X issu de X.Org avec TearFree par défaut, support de pilotes Nvidia anciens et récents, extension Xnamespace pour isoler les clients, gestion de siège via seatd.

## Comment c'est branché
```mermaid
flowchart TD
  C["client X11"] --> O["client.c"]
  O --> D["dispatch.c"]
  D --> W["window.c"]
  D --> X["xiquerydevice.c"]
  D --> G["glxcmds.c"]
  G --> R["render.c"]
  P["present.c"] --> M["modesetting driver.c"]
```

## Essayer
```bash
meson setup <prefix> build <meson_options>
ninja -C build install
```

## Coût et pièges
Le plus simple est le paquet de la distribution, s'il existe. Compiler demande aussi pilotes graphiques et d'entrée.

## Ce que ce n'est pas
Pas un compositeur Wayland ni un environnement de bureau.

## Alternatives
Aucune alternative nommée dans le README hormis X.Org, dont il dérive.

## Pour toi
Ignorer : composant système, à ne toucher que si ton poste dépend d'X11 et d'un pilote Nvidia ancien.

