---
schema: 1
depot: Azure/azure-sdk-for-net
source_readme_sha: 51f53fd2e0a61e25
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: entreprise
alertes: [télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# Azure/azure-sdk-for-net

> **Bibliothèques clientes .NET** pour appeler et administrer les services Azure depuis une application.

## Le problème
Appeler chaque API Azure à la main impose authentification, reprises et journalisation répétées.
Les comportements diffèrent d'un service à l'autre.

## Ce que ça fait vraiment
Fournit des paquets par service, clients et de gestion, sous les espaces de noms Azure.* et Azure.ResourceManager.*.
Les nouveaux partagent reprises HTTP, journalisation, transport et authentification via Azure.Core.
Les anciennes versions Microsoft.Azure.* subsistent.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["Développeur"] --> INF["Inference clients"]
  INF --> PIPE["HTTP pipeline"]
  PIPE --> AZ["Service Azure AI"]
  DEV --> MGMT["Management libraries"]
  MGMT --> ARM["Azure Resource Manager"]
```

## Essayer
Aucune commande globale documentée : chaque bibliothèque a son README dans le dossier sdk.

## Coût et pièges
SDK gratuit, mais les services Azure sont facturés à l'usage.
Télémétrie active par défaut ; la couper avec AZURE_TELEMETRY_DISABLED=true ou IsTelemetryEnabled.

## Ce que ce n'est pas
Pas le SDK Python : réservé à .NET.
Les paquets en préversion sont déconseillés par les auteurs pour la production.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer en data ou ML en Python ; utile seulement si ton équipe sert ses applications en .NET sur Azure.

