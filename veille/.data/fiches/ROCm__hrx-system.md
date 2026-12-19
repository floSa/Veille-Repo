---
schema: 1
depot: ROCm/hrx-system
source_readme_sha: c0dfda2b5928f369
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# ROCm/hrx-system

> Compilateur Loom, exécution et serveur d'inférence multi-modèles pour CPU, GPU et NPU AMD.

## Le problème
Déployer des modèles sur du matériel AMD dépend d'une pile lourde (LLVM, ROCm) difficile à embarquer.

## Ce que ça fait vraiment
Dépôt d'ingénierie du langage Loom : compilateur (C++ en sous-ensemble ou Loom IR) émettant ELF, HSACO, SPIR-V et WebAssembly. Un runtime partagé (CPU, Vulkan, GPU et NPU AMD en natif via `libamdf`) tourne sans ROCm. `loom-serve` héberge plusieurs modèles en HTTP. `libhrx` offre une API C avec couche de compatibilité HIP.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["Programme C++ ou Loom IR"] --> B["Compilateur Loom"]
  B --> C["Runtime partagé HAL"]
  C --> D["libamdf GPU et NPU AMD"]
  C --> E["Vulkan ou CPU"]
  B --> F["loom-serve"]
```

## Essayer
Aucune commande documentée : le README renvoie au guide de construction (Bazel, CMake) et à loom-dev.

## Coût et pièges
Gratuit. Matériel AMD pour les cibles natives. « Tech preview » : interfaces mouvantes, couverture de cibles variable. Le projet dit avoir été construit avec l'aide d'agents.

## Ce que ce n'est pas
Pas un composant officiel de ROCm. Ce n'est pas le point d'entrée pour lancer un modèle : voir loom-dev.

## Alternatives
Aucune alternative nommée ; le runtime partagé vient d'IREE.

## Pour toi
Surveiller : piste intéressante pour l'inférence AMD sans ROCm, mais en préversion et centrée sur le matériel AMD.

