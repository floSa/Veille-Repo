---
schema: 1
depot: SwiftyLab/MetaCodable
source_readme_sha: a0b4b2ebbea65a6e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SwiftyLab/MetaCodable

> **Macros Swift qui génèrent des implémentations `Codable` sur mesure.**

## Le problème
Des clés renommées, des JSON imbriqués ou des valeurs manquantes obligent à écrire beaucoup de code répétitif.

## Ce que ça fait vraiment
`@Codable` avec `@CodedAt`, `@CodedIn` et `@Default` génère encodage et décodage.
Gère les enums étiquetés de diverses façons ou sans étiquette.
Fournit des codeurs d'aide pour dates, base64 et séquences tolérantes.

## Comment c'est branché
```mermaid
flowchart TD
  COD["Codable.swift"] --> MP["MacroPlugin/Plugin.swift"]
  CAT["CodedAt.swift"] --> MP
  MP --> PCX["AttributeExpander.swift"]
  PCX --> VAR["EnumVariable.swift"]
  HC["HelperCoder.swift"] --> HCD["DateCoder.swift"]
  BP["MetaProtocolCodable"] --> PG["ProtocolGen/Generate.swift"]
```

## Essayer
Aucune commande documentée. Dépendance à ajouter à `Package.swift` :
```bash
# .package(url: "https://github.com/SwiftyLab/MetaCodable.git", from: "1.0.0")
```

## Coût et pièges
Gratuit, Swift 5.9 minimum (5.9.1 sous Windows). La macro a des limitations documentées à part.

## Ce que ce n'est pas
Ce n'est pas un format ni un validateur de schéma. Il ne sert qu'à du code Swift.

## Alternatives
Aucune alternative nommée dans le README, hors le `Codable` standard de Swift.

## Pour toi
Ignorer, car c'est du code d'application Swift, hors de la pile data habituelle.

