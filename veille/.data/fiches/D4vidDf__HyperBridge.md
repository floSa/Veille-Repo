---
schema: 1
depot: D4vidDf/HyperBridge
source_readme_sha: c2c7f4f438b18165
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# D4vidDf/HyperBridge

> **Application Android** transformant les notifications en îlots HyperOS sur téléphones Xiaomi.

## Le problème
L'affichage en îlot autour de la caméra d'HyperOS n'est pas exploité par beaucoup d'applications tierces.

## Ce que ça fait vraiment
Un service lit les notifications, les filtre puis les confie à un traducteur selon leur type : appel, média, navigation, téléchargement. Elle propose des thèmes, des widgets et des réglages par application, avec blocage de mots.

## Comment c'est branché
```mermaid
flowchart TD
  reader["NotificationReaderService.kt"] --> policy["NotificationCandidatePolicy.kt"]
  policy --> registry["TranslatorRegistry.kt"]
  registry --> theme["ThemeRepository.kt"]
  reader --> db["AppDatabase.kt"]
  ui["ThemeCreatorScreen.kt"] --> theme
```

## Essayer
Aucune commande : installation depuis Google Play ou l'APK des releases.

## Coût et pièges
Accès aux notifications, démarrage automatique et levée des restrictions de batterie sont nécessaires. L'application voit donc le contenu de toutes les notifications.

## Ce que ce n'est pas
Ce n'est pas utile hors appareils Xiaomi, POCO ou Redmi sous HyperOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : personnalisation de téléphone, sans lien avec la data.

