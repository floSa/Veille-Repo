---
schema: 1
depot: pmusolino/Wormholy
source_readme_sha: ce77e5c72936636f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# pmusolino/Wormholy

> **Inspecteur réseau embarqué** pour applications iOS, ouvert en secouant l'appareil.

## Le problème
Voir les requêtes HTTPS d'une application iOS demande un proxy et des certificats.
Le débogage en est ralenti.

## Ce que ça fait vraiment
Il s'active au chargement, sans import, en ajoutant un `URLProtocol` aux sessions `URLSession`.
Il enregistre requêtes et réponses, les filtre, calcule des statistiques.
Export en collection Postman ou en cURL.

## Comment c'est branché
```mermaid
flowchart TD
  C["WormholyConstructor.m"] --> S["MethodSwizzling.m"]
  S --> P["CustomHTTPProtocol.swift"]
  P --> St["Storage.swift"]
  St --> V["RequestsView.swift"]
  V --> D["RequestDetailView.swift"]
  D --> U["ShareUtils.swift"]
```

## Essayer
```bash
pod 'Wormholy', :configurations => ['Debug']
```

## Coût et pièges
iOS 16+, Xcode 15+.
À retirer impérativement des builds de production ; les requêtes capturées peuvent contenir des secrets.

## Ce que ce n'est pas
Ce n'est pas un proxy externe : il ne voit que le trafic de l'application.
Les sessions en arrière-plan ne sont pas captées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors développement iOS : aucun usage dans un flux data ou MLOps.

