---
schema: 1
depot: puppetlabs/puppetlabs-stdlib
source_readme_sha: b40eecf3169a9c29
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# puppetlabs/puppetlabs-stdlib

> **Bibliothèque standard Puppet** de fonctions et types, pour les auteurs de modules.

## Le problème
Sans base commune, chaque module Puppet réécrit les mêmes validations et fonctions.

## Ce que ça fait vraiment
Ajoute stages, faits, fonctions, types définis, types de données et providers, dont `file_line`.
La plupart sont chargés automatiquement ; `include stdlib` déclare les classes de stages et de gestion.
Les alias `Stdlib::*` valident chemins, URL, adresses IP, ports et URI de stockage objet.

## Comment c'est branché
```mermaid
flowchart TD
  M1["manifests/init.pp"] --> M2["manifests/stages.pp"]
  M1 --> M3["manifests/manage.pp"]
  DT["data/common.yaml"] --> M3
  T2["type/file_line.rb"] --> T3["provider/file_line/ruby.rb"]
  FA["lib/facter"] --> F1["lib/puppet/functions/stdlib"]
  F1 --> SP["spec/"]
```

## Essayer
```bash
# dans un manifeste Puppet
# node default { include stdlib }
```

## Coût et pièges
Il faut une infrastructure Puppet (Ruby). Puppet Enterprise ne l'inclut plus depuis 3.7.
Déclarer la dépendance dans `metadata.json`.

## Ce que ce n'est pas
Pas un outil de configuration à lui seul.
Les anciens types `Stdlib::Ipv4`, `Ipv6` et `Ip_address` ont disparu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utile uniquement si ton infrastructure est pilotée par Puppet, ce qui est rare en MLOps récent.

