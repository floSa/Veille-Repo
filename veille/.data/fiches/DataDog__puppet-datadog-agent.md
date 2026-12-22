---
schema: 1
depot: DataDog/puppet-datadog-agent
source_readme_sha: 1cfa6be541c003fc
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# DataDog/puppet-datadog-agent

> **Module Puppet** qui installe et configure l'agent Datadog sur Linux et Windows.

## Le problème
Déployer et configurer l'agent à la main sur un parc de machines est répétitif.

## Ce que ça fait vraiment
`init.pp` choisit le manifest de la plateforme, gère le service et génère la configuration des intégrations depuis des templates. Il peut épingler des intégrations et envoyer les rapports Puppet à Datadog.

## Comment c'est branché
```mermaid
flowchart TD
  PAR["params.pp"] --> INIT["init.pp"]
  INIT --> UBU["ubuntu.pp"]
  INIT --> WIN["windows.pp"]
  INIT --> SVC["service.pp"]
  MYSQL["integrations/mysql.pp"] --> TPL["mysql.yaml.erb"]
  INIT --> REP["reports.pp"]
  REP --> RB["datadog_reports.rb"]
```

## Essayer
```shell
puppet apply --modulepath <path_to_modules> <path_to_site.pp>
```
Après ajout de la classe `datadog_agent` avec `api_key` au manifeste.

## Coût et pièges
Puppet 7.34+ et un compte Datadog payant avec clé d'API. Le module v4 abandonne Puppet 6 et Agent v5.

## Ce que ce n'est pas
Ce n'est pas l'agent ni un outil de supervision autonome.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf parc géré par Puppet et supervisé par Datadog : pour des clusters de modèles, d'autres chemins d'installation s'appliquent souvent.

