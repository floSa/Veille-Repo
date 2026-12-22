---
schema: 1
depot: evolutionary-architecture/evolutionary-architecture-by-example
source_readme_sha: 927cfd56203541a7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# evolutionary-architecture/evolutionary-architecture-by-example

> Cours par l'exemple sur l'évolution d'une architecture .NET, pour développeurs et architectes.

## Le problème
La plupart des exemples vantent une seule architecture, ou restent trop simples ou trop lourds.
On manque de repères pour savoir quand changer de structure.

## Ce que ça fait vraiment
Fait évoluer une application de salle de sport, Fitnet, en quatre chapitres.
Projet unique en tranches verticales, puis modules séparés, puis extraction d'un microservice.
Termine par le DDD tactique, avec un journal des décisions d'architecture.
Chaque chapitre est un projet autonome en C# et .NET 9.

## Comment c'est branché
```mermaid
flowchart TD
  C1["Chapter-1-initial-architecture"] --> C2["Chapter-2-modules-separation"]
  C2 --> C3["Chapter-3-microservice-extraction"]
  C3 --> C4["Chapter-4-applying-tactical-domain-driven-design"]
  CT["Fitnet.Contracts"] --> C3
  CM["Fitnet.Common"] --> C3
```

## Essayer
Aucune commande documentée dans ce README : chaque chapitre a son propre README de lancement.

## Coût et pièges
Gratuit. Le besoin réel est .NET 9 ; Docker figure parmi les plateformes utilisées.
Commencer par le chapitre 1, les suivants supposent les précédents acquis.

## Ce que ce n'est pas
Pas un gabarit prêt à copier en production : les auteurs demandent d'adapter les choix au contexte.
Le choix du frontend et la journalisation sont laissés au lecteur.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
La démarche (découpage par sous-domaines, extraction au bon moment) se transpose aux plateformes ML, mais le code .NET limite la réutilisation.

