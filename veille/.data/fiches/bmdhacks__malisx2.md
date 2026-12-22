---
schema: 1
depot: bmdhacks/malisx2
source_readme_sha: b7f695e083c19544
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# bmdhacks/malisx2

> **Pilote Vulkan pour GPU Arm Mali, chargé par des émulateurs Android à la place du système.**

## Le problème
Les pilotes Mali livrés avec les téléphones limitent les performances et les fonctions des émulateurs.

## Ce que ça fait vraiment
Parle au pilote noyau kbase d'Arm, sur les architectures Mali v7 et v9 à v12, avec Vulkan 1.1 à 1.3. Conçu d'abord pour ARMSX2, il sert aussi Dolphin, Eden ou Vita3K-Plus. Les shaders passent par le compilateur de Mesa. Un point d'entrée non implémenté journalise et échoue.

## Comment c'est branché
```mermaid
flowchart TD
  ICD["mali_icd.c"] --> DEV["mali_device.c"]
  DEV --> CMD["mali_cmd_buffer.c"]
  CMD --> Q["mali_queue.c"]
  Q --> CSF["csf.c"]
  Q --> JM["jm.c"]
  DEV --> PIPE["mali_pipeline.c"]
  PIPE --> COMP["mali_compiler.c"]
```

## Essayer
```bash
meson setup build
ninja -C build
```

## Coût et pièges
Il faut les sources Mesa au commit épinglé, meson, rustc, bindgen et, pour certains shaders, LLVM. Les cartes avec seulement Panthor ou Panfrost ne sont pas couvertes.

## Ce que ce n'est pas
Ce n'est pas un pilote de calcul pour l'inférence : la cible est le rendu d'émulateurs. Mali G71, G72 et l'architecture 13 ne sont pas servis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car il vise l'émulation de consoles et n'apporte rien à l'entraînement ni à l'inférence de modèles.

