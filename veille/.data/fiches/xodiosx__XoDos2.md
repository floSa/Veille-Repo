---
schema: 1
depot: xodiosx/XoDos2
source_readme_sha: 0cb5e4fd777d8f46
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# xodiosx/XoDos2

> **Bureau Linux sur Android sans root, avec Wine pour des programmes Windows.**

## Le problème
Obtenir un environnement Linux complet sur téléphone sans root ni conflit avec Termux.

## Ce que ça fait vraiment
Application Flutter qui lance un rootfs via proot, avec affichage X11 ou VNC.
Wine et Box64 exécutent des programmes Windows x86-64.
Contrôles tactiles et manette.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages.dart"]
  M --> MA["MainActivity.kt"]
  MA --> J["jniLibs - proot busybox"]
  P --> X["x11_flutter"]
  P --> V["avnc_flutter"]
  J --> R["extra/rootfs"]
```

## Essayer
```bash
git clone https://github.com/xodiosx/XoDos2.git && cd XoDos2 && flutter build apk --target-platform android-arm64 --split-per-abi
```

## Coût et pièges
Gratuit, mais sans licence déclarée malgré la mention « open source ».
Android 12+ peut tuer les processus ; une exception est à configurer.

## Ce que ce n'est pas
Pas une machine virtuelle complète.
Les performances annoncées ne sont pas mesurées dans le README.

## Alternatives
- Termux : l'environnement avec lequel XoDos dit ne pas entrer en conflit.

## Pour toi
Ignorer : curiosité mobile sans licence, inadaptée à un travail data ou ML.

