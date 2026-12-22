---
schema: 1
depot: apple/swift-asn1
source_readme_sha: 7ce59c3e72a8dc66
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# apple/swift-asn1

> **Types ASN.1 et sérialisation DER en Swift, pour les développeurs manipulant de la cryptographie.**

## Le problème
Certificats et clés reposent sur ASN.1 et DER, pénibles à analyser correctement à la main.

## Ce que ça fait vraiment
Représente un objet ASN.1 en arbre de `ASN1Node`, le parse depuis des octets DER et le resérialise.
Fournit des types de base (entiers, identifiants d'objet, dates) et la gestion PEM.

## Comment c'est branché
```mermaid
flowchart TD
  B["DER.swift"] --> A["ASN1.swift"]
  C["BER.swift"] --> A
  A --> D["Errors.swift"]
  E["ASN1Integer.swift"] --> B
  G["ObjectIdentifier.swift"] --> B
  H["PEMDocument.swift"] --> B
```

## Essayer
Aucune commande shell documentée. Ajouter `.package(url: "https://github.com/apple/swift-asn1.git", .upToNextMajor(from: "1.0.0"))` puis le produit `SwiftASN1`.

## Coût et pièges
Gratuit (Apache-2.0). Demande un projet Swift.
La documentation détaillée est hors README.

## Ce que ce n'est pas
Pas une bibliothèque de chiffrement ni de validation de certificats.
Le README présente surtout DER, pas les autres encodages ASN.1.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : brique cryptographique Swift, inutile tant que tes pipelines ne sont pas écrits en Swift.

