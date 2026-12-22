---
schema: 1
depot: envoyproxy/envoy
source_readme_sha: 95eedff696c394a5
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# envoyproxy/envoy

> **Proxy réseau** en périphérie, au milieu ou à côté des services, pour équipes d'infrastructure.

## Le problème
Dans un système en microservices, routage, équilibrage, réessais et métriques se réécrivent dans chaque service.
Ces comportements divergent et deviennent difficiles à observer.

## Ce que ça fait vraiment
Accepte les connexions sur des listeners, les fait passer dans une chaîne de filtres, puis choisit un cluster amont.
Le gestionnaire de clusters répartit la charge entre les instances.
La configuration se pousse à chaud par les API xDS.
Une interface d'administration et des sorties de stats et de logs accompagnent le tout.

## Comment c'est branché
```mermaid
flowchart TD
  E["Clients externes"] --> L["Listeners et connexions"]
  L --> F["Chaîne de filtres"]
  F --> C["Cluster Manager"]
  C --> U["Services amont"]
  D["Configuration xDS"] --> L
  D --> C
  C --> O["Stats et logs"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation officielle et aux exemples.

## Coût et pièges
Gratuit, mais à héberger soi-même ; la configuration xDS suppose souvent un plan de contrôle à fournir.
Le build ppc64le est au mieux, hors politique de sécurité.

## Ce que ce n'est pas
Ce n'est pas un plan de contrôle : il reçoit la configuration, il ne la décide pas.
Ce n'est pas un serveur d'applications, et le README n'explique pas comment l'installer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile quand on sert des modèles derrière plusieurs services, mais surdimensionné pour un seul point d'inférence.

