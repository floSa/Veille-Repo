---
schema: 1
depot: woheller69/FreeDroidWarn
source_readme_sha: 3407b8758e693e36
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# woheller69/FreeDroidWarn

> Bibliothèque Android affichant un avertissement contre la vérification des développeurs imposée par Google.

## Le problème
Google annonce exiger l'identité des développeurs sur les appareils certifiés. Les utilisateurs d'applications libres ne le savent pas forcément.

## Ce que ça fait vraiment
Une seule classe affiche une boîte de dialogue au moment d'une mise à jour, avec un texte traduit en de nombreuses langues. Aucun appel réseau. Le README détaille aussi l'installation d'APK par ADB.

## Comment c'est branché
```mermaid
flowchart TD
  H["Application hôte"] --> F["FreeDroidWarn.java"]
  F --> AN["Android framework"]
  F --> S["values/strings.xml"]
  G["library/build.gradle"] --> F
  R["README.md"] --> H
```

## Essayer
Pas de commande shell ; dépendance Gradle via JitPack :
```gradle
implementation 'com.github.woheller69:FreeDroidWarn:V1.+'
```

## Coût et pièges
Gratuit. La version `V1.+` n'est pas figée : un projet reproductible doit l'épingler.

## Ce que ce n'est pas
Ce n'est pas un contournement de la vérification. Le texte affiché prend position et annonce que l'application ne marchera plus.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : message militant pour développeurs Android, hors de votre champ.

