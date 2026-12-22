---
schema: 1
depot: DataDog/chef-datadog
source_readme_sha: ad00a3cbc29d4cda
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# DataDog/chef-datadog

> **Cookbook Chef** qui installe et configure l'agent Datadog sur Linux et Windows.

## Le problème
Déployer un agent de supervision à la main sur un parc dérive vite.
Chaque intégration demande son fichier de configuration.

## Ce que ça fait vraiment
La recette `dd-agent` installe l'agent (v7 par défaut, v6 et v5 possibles) et rend `datadog.yaml`.
Des recettes et la ressource `datadog_monitor` activent les intégrations.
La ressource `datadog_integration` fige la version d'une intégration.
`system-probe` configure la supervision réseau et de services.

## Comment c'est branché
```mermaid
flowchart TD
AD["attributes/default.rb"] --> DA["recipes/dd-agent.rb"]
DA --> IL["recipes/_install-linux.rb"]
DA --> IW["recipes/_install-windows.rb"]
DA --> DY["datadog.yaml.erb"]
MO["recipes/mongo.rb"] --> RI["resources/integration.rb"]
SP["spec/dd-agent_spec.rb"] --> DA
```

## Essayer
```bash
knife cookbook site install datadog
berks upload
```

## Coût et pièges
Compte Datadog payant à l'usage, clés d'API et d'application, serveur Chef (client 12.7 minimum).
Les clés en attributs sont stockées en clair sur le serveur Chef ; préférer `run_state`.

## Ce que ce n'est pas
Pas l'agent lui-même ni un outil de supervision autonome.
Sans Chef, il ne sert à rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer si tu n'as pas un parc géré par Chef avec Datadog, les deux étant des prérequis stricts.

