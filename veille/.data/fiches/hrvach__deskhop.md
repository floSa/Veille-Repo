---
schema: 1
depot: hrvach/deskhop
source_readme_sha: c6ef0b17cf45f241
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# hrvach/deskhop

> **Boîtier à deux Raspberry Pi Pico pour partager clavier et souris entre deux ordinateurs.**

## Le problème
Les boîtiers USB de commutation sont lents et peu pratiques quand on alterne entre deux machines.

## Ce que ça fait vraiment
Se place entre clavier, souris et les deux ordinateurs, sans logiciel à installer.
Bascule par raccourci clavier ou en glissant la souris d'un écran à l'autre.
Isole galvaniquement les deux sorties et ne transmet aucune donnée entre elles.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.c"] --> tasks["tasks.c"]
  tasks --> kb["keyboard.c"]
  tasks --> mouse["mouse.c"]
  kb --> proto["protocol.c"]
  mouse --> proto
  main --> usb["usb.c"]
  usb --> hid["hid_parser.c"]
```

## Essayer
```bash
cmake -S . -B build
cmake --build build
docker-compose -f misc/docker.yml run --rm build_container
```
Des images `.uf2` précompilées sont aussi fournies.

## Coût et pièges
Matériel à acheter (moins de 15 € de composants), soudure et impression 3D du boîtier.
Les deux ordinateurs doivent alimenter leur carte ; configuration web sous Chromium seulement.

## Ce que ce n'est pas
Pas de copier-coller entre machines, par choix de sécurité.
Plusieurs écrans par sortie restent expérimentaux sur Windows et macOS.

## Alternatives
input-leap, Barrier : solutions logicielles libres si tu ne veux pas de matériel.

## Pour toi
Intéressant si tu jongles entre un portable et une station GPU sans pouvoir installer de logiciel ; sinon une solution logicielle suffit.

