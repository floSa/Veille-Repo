---
schema: 1
depot: Kyant0/AndroidLiquidGlass
source_readme_sha: 8aecd8bde9985e31
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# Kyant0/AndroidLiquidGlass

> **Effet verre liquide** personnalisable pour interfaces Compose Multiplatform.

## Le problème
Reproduire un effet de verre avec flou et réfraction demande des shaders.

## Ce que ça fait vraiment
Modificateur de dessin qui applique à un arrière-plan effets, lentille, reflets et ombres ; une application catalogue montre des boutons, curseurs et onglets.

## Comment c'est branché
```mermaid
flowchart TD
  A["MainContent.kt"] --> EX["destinations"]
  EX --> B["Backdrop.kt"]
  D["DrawBackdropModifier.kt"] --> L["LayerBackdrop.kt"]
  L --> B
  D --> S["BackdropEffectScope.kt"]
  S --> C["RuntimeShaderCache.kt"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Installation et versions requises non décrites dans le README.

## Ce que ce n'est pas
Pas une bibliothèque de composants : les boutons montrés sont des exemples à recréer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : effet visuel mobile, sans usage data ou IA.

