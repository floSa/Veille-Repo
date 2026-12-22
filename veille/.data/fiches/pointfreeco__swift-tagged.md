---
schema: 1
depot: pointfreeco/swift-tagged
source_readme_sha: c8663803d2a04592
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# pointfreeco/swift-tagged

> **Type enveloppe** Swift qui distingue à la compilation des valeurs de même type brut.

## Le problème
Deux identifiants `Int` sont interchangeables pour le compilateur. On peut charger l'abonnement du mauvais utilisateur sans erreur.

## Ce que ça fait vraiment
`Tagged<Tag, Brut>` crée des types distincts à partir d'un type de base.
Égalité, hachage, comparaison, encodage, littéraux et arithmétique suivent le type brut.
Deux modules optionnels couvrent le temps (secondes, millisecondes) et l'argent (dollars, centimes).

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> T["Tagged.swift"]
  T --> U["UUID.swift"]
  T --> M["TaggedMoney.swift"]
  T --> TI["TaggedTime.swift"]
  TT["TaggedTests.swift"] --> T
  MT["TaggedMoneyTests.swift"] --> M
```

## Essayer
Ajouter la dépendance dans `Package.swift` ; aucune commande documentée :
```bash
# .package(url: "https://github.com/pointfreeco/swift-tagged", from: "0.6.0")
```

## Coût et pièges
Gratuit ; besoin réel : Swift et SwiftPM. Des balises distinctes sont à déclarer pour deux chaînes d'un même conteneur.

## Ce que ce n'est pas
Pas une validation de contenu : un `Email` peut contenir n'importe quelle chaîne. `TaggedMoney` ne gère pas les devises.

## Alternatives
Aucun dépôt alternatif ; le README compare seulement avec `typealias` et `RawRepresentable`.

## Pour toi
Hors sujet sauf développement Swift ; l'idée de types étiquetés se retrouve en Python avec les outils de typage, à retenir comme principe.

