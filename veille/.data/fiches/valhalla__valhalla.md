---
schema: 1
depot: valhalla/valhalla
source_readme_sha: 8525cb16aa39f940
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# valhalla/valhalla

> **Moteur de routage** sur données OpenStreetMap, avec isochrones, matrices et map matching.

## Le problème
Calculer des temps de trajet à grande échelle via une API commerciale coûte cher et interdit le hors-ligne.

## Ce que ça fait vraiment
Découpe OpenStreetMap en tuiles de graphe, puis calcule itinéraires, matrices temps et distance, isochrones, échantillonnage d'altitude, recalage de traces GPS et tournées. Les coûts sont ajustables à l'exécution. Disponible en API HTTP, en mode ponctuel, et via Python, NodeJS ou Rust.

## Comment c'est branché
```mermaid
flowchart TD
  LUA["lua/graph.lua"] --> MJO["src/mjolnir"]
  MJO --> BAL["src/baldr tuiles"]
  BIN["src/bindings"] --> LOK["src/loki"]
  LOK --> THO["src/thor"]
  LOK --> MEI["meili map matching"]
  THO --> BAL
  MEI --> BAL
```

## Essayer
```bash
npm install @valhallajs/valhallajs
cargo add valhalla
```
Le paquet PyPI `pyvalhalla` fournit aussi les exécutables.

## Coût et pièges
Gratuit. Il faut construire les tuiles, coûteux sur une grande zone (ressources non chiffrées dans le README). Le serveur de démonstration est limité en débit. Sous Windows, tout n'est pas pris en charge.

## Ce que ce n'est pas
Ce n'est pas une carte ni un géocodeur. La qualité dépend des données OpenStreetMap, sans trafic temps réel annoncé ici.

## Alternatives
Aucune nommée comme remplaçante ; OSRM n'est cité que pour sa politique d'usage.

## Pour toi
Très bon candidat si tu fabriques des variables géographiques (temps d'accès, isochrones, map matching), sinon rien à faire.

