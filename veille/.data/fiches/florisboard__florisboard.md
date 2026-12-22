---
schema: 1
depot: florisboard/florisboard
source_readme_sha: 40c10e6ce5892ef4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# florisboard/florisboard

> **Clavier Android libre et respectueux de la vie privée, encore en bêta.**

## Le problème
Les claviers propriétaires voient tout ce que tu tapes.
Les alternatives libres sont souvent peu personnalisables.

## Ce que ça fait vraiment
Clavier pour Android 8 et plus, avec gestionnaire de presse-papiers, thèmes, emojis et extensions.
Une boutique communautaire distribue des thèmes.
Le traitement reste sur l'appareil selon la description d'architecture.

## Comment c'est branché
```mermaid
flowchart TD
  OS["Android OS"] --> SVC["FlorisImeService.kt"]
  SVC --> IN["InputEventDispatcher.kt"]
  IN --> KM["KeyboardManager.kt"]
  IN --> NLP["NlpManager.kt"]
  KM --> LM["LayoutManager.kt"]
  SVC --> CLIP["ClipboardFileStorage.kt"]
```

## Essayer
```bash
apksigner verify --print-certs florisboard--.apk
```

## Coût et pièges
Gratuit ; installation par Google Play (groupe de test), Obtainium ou APK.
Vérifie l'empreinte de signature d'un APK manuel.

## Ce que ce n'est pas
Pas de suggestions de mots ni de correcteur dans les versions actuelles.
Pas de version iOS.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller pour la confidentialité sur ton téléphone ; l'absence de suggestions le rend inconfortable au quotidien.

