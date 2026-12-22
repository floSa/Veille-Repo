---
schema: 1
depot: DataDog/integrations-core
source_readme_sha: d32e076fcebbd97b
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer, clé d'API, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# DataDog/integrations-core

> **Intégrations officielles** de l'Agent Datadog pour superviser bases, services et équipements.

## Le problème
Collecter des métriques de dizaines de technologies demande autant de sondes à écrire et maintenir.
Les formats diffèrent d'un service à l'autre.

## Ce que ça fait vraiment
Chaque dossier contient le check Python d'un service (postgres, mysql, snmp, mongo) avec ses tests.
Les checks héritent d'un socle commun et sont développés avec l'outil `ddev`.
Ils sont livrés dans les paquets de l'Agent.

## Comment c'est branché
```mermaid
flowchart TD
  BASE["datadog_checks_base"] --> PG["postgres/datadog_checks"]
  BASE --> MY["mysql/datadog_checks"]
  BASE --> SN["snmp/datadog_checks"]
  DDEV["ddev/src"] --> DEV["datadog_checks_dev"]
  DEV --> PG
  PG --> REQ["agent_requirements.in"]
```

## Essayer
Aucune commande dans le README : installer l'Agent Datadog, qui embarque ces intégrations.

## Coût et pièges
Code sous BSD-3-Clause, mais l'envoi des métriques suppose un compte Datadog facturé à l'usage et une clé d'API.

## Ce que ce n'est pas
Pas une plateforme de supervision autonome.
Les nouvelles intégrations se proposent dans un autre dépôt, `integrations-extras`.

## Alternatives
- DataDog/integrations-extras : pour les intégrations ajoutées par des contributeurs.

## Pour toi
À surveiller si ta production est déjà sur Datadog, et utile comme modèle de checks Python testés ; sinon sans objet.

