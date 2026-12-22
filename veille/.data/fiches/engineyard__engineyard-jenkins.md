---
schema: 1
depot: engineyard/engineyard-jenkins
source_readme_sha: 85516d4565f79fef
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# engineyard/engineyard-jenkins

> **Gem obsolète reliant Jenkins à Engine Yard AppCloud**, pour l'intégration continue d'applications Rails.

## Le problème
Tester sur une machine différente de la production masque des écarts d'environnement.

## Ce que ça fait vraiment
Installe un serveur Jenkins sur AppCloud.
Transforme les environnements suffixés _ci en esclaves Jenkins et crée un job par application.
Déprécié au profit d'eycloud-app-jenkins.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/ey-jenkins"] --> CLIRB["cli.rb"]
  CLIRB --> MAINRB["engineyard-jenkins.rb"]
  MAINRB --> ENV["appcloud_env.rb"]
  FEA["features/install.feature"] --> BIN
  SPEC["appcloud_env_spec.rb"] --> ENV
```

## Essayer
```bash
gem install engineyard-jenkins
ey-jenkins install_server
ey-jenkins install .
```

## Coût et pièges
Compte Engine Yard AppCloud et Ruby nécessaires. Dernier push en 2012.

## Ce que ce n'est pas
Ce n'est pas un greffon Jenkins actuel.
Ce n'est plus un projet supporté.

## Alternatives
- eycloud-app-jenkins : le successeur désigné par le README.

## Pour toi
À ignorer : outil abandonné depuis plus de dix ans et lié à un service particulier.

