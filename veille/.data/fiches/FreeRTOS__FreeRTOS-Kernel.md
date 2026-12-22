---
schema: 1
depot: FreeRTOS/FreeRTOS-Kernel
source_readme_sha: 343f07facc543d25
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# FreeRTOS/FreeRTOS-Kernel

> **Noyau temps réel embarqué** avec ses portages, pour les développeurs de microcontrôleurs.

## Le problème
Coordonner plusieurs tâches sur un microcontrôleur sans noyau oblige à écrire soi-même ordonnancement et synchronisation.

## Ce que ça fait vraiment
Le noyau tient dans `tasks.c`, `queue.c` et `list.c`, avec des coroutines optionnelles.
Fournit files, sémaphores, groupes d'événements, temporisateurs et tampons de flux.
Les dossiers `portable` adaptent le code au processeur et au compilateur ; plusieurs gestionnaires de tas sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application"] --> TASK["tasks.c"]
  TASK --> LIST["list.c"]
  APP --> Q["queue.c"]
  APP --> TIM["timers.c"]
  TIM --> Q
  TASK --> PORT["portable/"]
  TASK --> HEAP["portable/MemMang"]
```

## Essayer
```bash
git submodule add https://github.com/FreeRTOS/FreeRTOS-Kernel.git
git submodule update --init
```

## Coût et pièges
Gratuit (MIT). Un `FreeRTOSConfig.h` adapté à la cible est obligatoire.
Il faut le matériel et la chaîne de compilation croisée correspondants.

## Ce que ce n'est pas
Pas un système d'exploitation complet ni une application.
Les démonstrations sont dans le dépôt FreeRTOS/FreeRTOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pertinent seulement pour de l'IA embarquée sur microcontrôleur ; sinon hors champ.

