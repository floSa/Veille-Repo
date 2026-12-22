---
schema: 1
depot: LagrangeDev/Lagrange.Core
source_readme_sha: 4926cb34e3da7814
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# LagrangeDev/Lagrange.Core

> **Implémentation C# du protocole NTQQ**, pour créer des bots sur la messagerie chinoise QQ.

## Le problème
Piloter un compte QQ par programme suppose de reproduire son protocole.

## Ce que ça fait vraiment
`BotContext` pilote les services internes, avec une sérialisation protobuf maison.
Paquet NuGet pour .NET, ABI C via `Lagrange.Core.NativeAPI` pour d'autres langages.
`Lagrange.Milky` expose un service web utilisable par des cadres de bots comme NoneBot.
La branche actuelle est la V2.

## Comment c'est branché
```mermaid
flowchart TD
  milky["Lagrange.Milky"] --> bot["BotContext.cs"]
  native["Lagrange.Core.NativeAPI"] --> bot
  bot --> intern["Lagrange.Core/Internal"]
  bot --> msg["MessageBuilder.cs"]
  intern --> proto["Lagrange.Proto"]
  msg --> codec["Lagrange.Codec"]
```

## Essayer
```bash
# Aucune commande documentée : ajouter le paquet NuGet au projet .NET.
```

## Coût et pièges
Environnement .NET et un compte QQ. Aucune licence déclarée.
Un client non officiel peut entraîner la suspension du compte ; le README renvoie toute responsabilité à l'utilisateur.

## Ce que ce n'est pas
Pas une API officielle de Tencent.
La V1 est abandonnée et reste sur sa branche.

## Alternatives
- OpenShamrock : bot OneBot basé sur Xposed.
- Chronocat : cadre Satori basé sur Electron.

## Pour toi
Ignorer : sans licence, lié à QQ et à un protocole non officiel, donc sans usage dans un contexte professionnel data.

