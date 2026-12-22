---
schema: 1
depot: iSoron/uhabits
source_readme_sha: 00fef31d16668e8e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# iSoron/uhabits

> **Application Android de suivi d'habitudes**, hors ligne et sans publicité.

## Le problème
Tenir une habitude sans retour visuel est difficile, et beaucoup d'applications réclament un compte.

## Ce que ça fait vraiment
Calcule un score de force par habitude, gère des rythmes souples, des rappels et des widgets.
Stockage local SQLite, export CSV ou base complète.
Ajout possible depuis des applications comme Tasker.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> L["ListHabitsActivity.kt"]
  L --> CTRL["HabitCardListController.kt"]
  REM["ReminderController.kt"] --> NOT["NotificationTray.kt"]
  W["StackWidgetService.kt"] --> REPO["HabitRepository.kt"]
  OPEN["HabitsDatabaseOpener.kt"] --> DB["SQLite"]
```

## Essayer
Aucune commande documentée. Installation par Google Play, F-Droid ou l'APK des releases.

## Coût et pièges
Gratuit, sans achat intégré. Un APK installé à la main ne se met pas à jour seul.

## Ce que ce n'est pas
Ce n'est pas un service synchronisé entre appareils.
Le README ne mentionne aucune version iOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer côté métier : application personnelle, à installer seulement si tu veux exporter tes propres données d'habitudes en CSV.

