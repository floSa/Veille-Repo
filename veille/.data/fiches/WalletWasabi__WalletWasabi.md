---
schema: 1
depot: WalletWasabi/WalletWasabi
source_readme_sha: 067b857497aabafa
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# WalletWasabi/WalletWasabi

> **Portefeuille Bitcoin de bureau** non dépositaire, axé sur la confidentialité des transactions.

## Le problème
La chaîne Bitcoin est publique : les paiements se recoupent facilement.
Confier ses clés à un tiers ajoute un risque.

## Ce que ça fait vraiment
Application C# à interface Avalonia.
La bibliothèque `WalletWasabi` gère blockchain, Tor et le protocole de coinjoin WabiSabi.
`WalletWasabi.Coordinator` orchestre les tours de coinjoin.
Un démon sans interface existe aussi.

## Comment c'est branché
```mermaid
flowchart TD
  D["Fluent.Desktop"] --> F["WalletWasabi.Fluent"]
  F --> C["WalletWasabi.Client"]
  DA["WalletWasabi.Daemon"] --> C
  C --> K["WalletWasabi"]
  K --> W["WabiSabi"]
  O["Coordinator"] --> W
```

## Essayer
```bash
git clone --depth=1 --single-branch --branch=master https://github.com/WalletWasabi/WalletWasabi.git
cd WalletWasabi/WalletWasabi.Fluent.Desktop
dotnet build
```

## Coût et pièges
La compilation demande le SDK .NET 10, dont la télémétrie se désactive par variable d'environnement.
Les frais de réseau et de coinjoin sont à prévoir ; leur montant n'est pas documenté ici.

## Ce que ce n'est pas
Ce n'est pas un anonymat garanti ni un portefeuille mobile.
La perte des clés est irréversible dans un portefeuille non dépositaire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil financier personnel, sans rapport avec la data ou le MLOps.

