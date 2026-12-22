---
schema: 1
depot: rakyll/hey
source_readme_sha: 45224023b4b88d26
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# rakyll/hey

> **Petit générateur de charge HTTP** en ligne de commande, pour développeurs testant une application web.

## Le problème
Sans outil, on ne sait pas comment un service tient sous requêtes concurrentes. Écrire un script de charge maison est fastidieux.

## Ce que ça fait vraiment
Envoie un nombre ou une durée de requêtes avec un niveau de concurrence et un débit limité au choix, puis affiche des statistiques, ou du CSV. Gère HTTP/2, en-têtes, corps de requête, authentification basique et proxy.

## Comment c'est branché
```mermaid
flowchart TD
  H["hey.go lit les options"] --> R["requester.go workers"]
  R --> NO["now_other.go"]
  R --> NW["now_windows.go"]
  R --> RP["report.go statistiques"]
  RP --> PR["print.go affichage"]
```

## Essayer
```bash
brew install hey
hey -n 1000 -c 100 https://google.com
hey -z 30s https://google.com
```

## Coût et pièges
Gratuit. Le nombre total de requêtes doit être au moins égal à la concurrence, et `-z` fait ignorer `-n`. Ne tester que des services que l'on a le droit de charger.

## Ce que ce n'est pas
Pas un outil de scénarios multi-étapes ni de test distribué. La seule sortie alternative documentée est le CSV.

## Alternatives
- tarekziade/boom : l'outil Python dont hey s'inspire et dont il portait d'abord le nom.

## Pour toi
À adopter pour mesurer vite la tenue d'une API d'inférence, parce qu'une seule commande donne débit et latences.

