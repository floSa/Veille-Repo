---
schema: 1
depot: lineofflight/frankfurter
source_readme_sha: c38ff80d009af68a
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# lineofflight/frankfurter

> **API** de taux de change issus de banques centrales, pour développeurs et analystes.

## Le problème
Les taux de change fiables et historiques sont dispersés entre banques centrales, chacune avec son format.

## Ce que ça fait vraiment
Sert plus de 200 devises depuis plus de 100 sources officielles, mises à jour chaque jour, avec un historique depuis 1948.
Mélange les sources ou interroge un fournisseur précis, et expose la couverture disponible.
API publique ou instance auto-hébergée en Docker avec base SQLite.

## Comment c'est branché
```mermaid
flowchart TD
  CR["config.ru"] --> AP["lib/app.rb"]
  AP --> VE["lib/versions v1 et v2"]
  VE --> BC["lib/base_conversion.rb"]
  TK["lib/tasks"] --> PV["lib/provider"]
  PV --> DB["base SQLite"]
  VE --> DB
```

## Essayer
```bash
docker run -d --init -p 8080:8080 lineofflight/frankfurter
```

## Coût et pièges
Gratuit. Sans volume monté, la base est éphémère et le rattrapage initial laisse des réponses vides.
Certains fournisseurs demandent une clé gratuite, facultative.

## Ce que ce n'est pas
Pas des cours en temps réel ni des prix de marché négociables.
La couverture annoncée peut comporter des trous.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour convertir des devises dans un pipeline data : sources officielles, sans clé, hébergeable.

