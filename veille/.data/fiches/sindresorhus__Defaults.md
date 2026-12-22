---
schema: 1
depot: sindresorhus/Defaults
source_readme_sha: fa1c1f26e55ed248
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# sindresorhus/Defaults

> **Bibliothèque Swift** typée autour de UserDefaults, pour développeurs d'applications Apple.

## Le problème
UserDefaults manipule des clés sous forme de texte et des valeurs par défaut dispersées dans le code.
Les erreurs de type n'apparaissent qu'à l'exécution.

## Ce que ça fait vraiment
On déclare chaque clé une fois avec son type et sa valeur par défaut.
Elle gère Codable et NSSecureCoding, l'observation des changements, la synchronisation iCloud et des wrappers SwiftUI.
Les données sont sérialisées en JSON, donc lisibles au débogage. L'auteur l'utilise dans ses applications.

## Comment c'est branché
```mermaid
flowchart TD
  DEF["Defaults.swift"] --> PROT["Defaults+Protocol.swift"]
  PROT --> BR["Defaults+Bridge.swift"]
  DEF --> UD["UserDefaults.swift"]
  DEF --> OBS["Observation.swift"]
  DEF --> ICL["Defaults+iCloud.swift"]
  DEF --> SUI["SwiftUI.swift"]
```

## Essayer
Aucune commande documentée : ajouter `https://github.com/sindresorhus/Defaults` dans Swift Package Manager sous Xcode, puis déclarer une clé avec `Key<Double>("quality", default: 0.8)`.

## Coût et pièges
Gratuit, MIT. Nécessite macOS 11, iOS 14, tvOS 14, watchOS 9 ou visionOS 1 au minimum.

## Ce que ce n'est pas
Pas une base de données ni un coffre à secrets : c'est une façade sur UserDefaults.
Pas utilisable hors des plateformes Apple d'après le README.

## Alternatives
Aucun dépôt concurrent nommé dans le README ; la comparaison porte sur `@AppStorage`, fourni par SwiftUI.

## Pour toi
À ignorer en data / IA : la bibliothèque ne sert qu'au développement d'applications Apple.

