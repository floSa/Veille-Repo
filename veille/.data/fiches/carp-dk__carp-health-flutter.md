---
schema: 1
depot: carp-dk/carp-health-flutter
source_readme_sha: 55896072579ae12d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# carp-dk/carp-health-flutter

> **Plugin Flutter** lisant et écrivant les données d'Apple Health et Health Connect.

## Le problème
Les deux plateformes santé ont des API natives différentes.

## Ce que ça fait vraiment
Gère permissions, lecture, écriture, entraînements, tracés GPS, repas et suppression.
L'API de `lib/health.dart` appelle le code natif par canal de plateforme.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/lib"] --> HD["lib/health.dart"]
  HD --> S["lib/src"]
  S --> A["android/src Health Connect"]
  S --> I["ios/health HealthKit"]
  T["test/unit"] --> S
```

## Essayer
Aucune commande d'installation documentée. Appel type :
```dart
final health = Health();
await health.configure();
bool requested = await health.requestAuthorization(types);
```

## Coût et pièges
iOS 15 minimum, application Health Connect sur Android, lecture limitée à 30 jours sans permission d'historique.
Données de santé : politique de confidentialité exigée par Google.

## Ce que ce n'est pas
Google Fit n'est plus pris en charge.
Le filtrage des saisies manuelles sur Android n'est pas fiable.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf collecte de données santé par appli mobile : ce n'est pas un outil d'analyse.

