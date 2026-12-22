---
schema: 1
depot: aws/aws-codedeploy-agent
source_readme_sha: 6fa3ba65fbbec544
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# aws/aws-codedeploy-agent

> **Agent AWS CodeDeploy** qui applique les déploiements sur instances EC2 ou serveurs sur site.

## Le problème
CodeDeploy ne peut déployer sur une machine sans logiciel local exécutant ses instructions.

## Ce que ça fait vraiment
Réécriture en Rust : un démon interroge le service, télécharge la révision (S3, GitHub, local).
Il l'installe selon l'AppSpec puis exécute les scripts de cycle de vie.
L'état des déploiements est suivi dans `runtime/`.

## Comment c'est branché
```mermaid
flowchart TD
  MN["src/main.rs"] --> DA["daemon/"]
  DA --> CP["command_poller"]
  CP --> CC["codedeploy-commands/client.rs"]
  CP --> HC["command_dispatcher.rs"]
  HC --> BD["bundle_downloader"]
  HC --> IN["installer/core.rs"]
  HC --> LE["lifecycle_event/executor.rs"]
```

## Essayer
```bash
git clone https://github.com/aws/aws-codedeploy-agent.git
cd aws-codedeploy-agent
cargo build --release
codedeploy-agent start
codedeploy-agent status
```

## Coût et pièges
Rust et Cargo pour compiler. Un compte AWS et le service CodeDeploy sont indispensables ; les instances sont facturées.

## Ce que ce n'est pas
Pas nécessaire pour les déploiements ECS ou Lambda.
Pas un outil de déploiement autonome.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : à connaître si tu livres des modèles sur EC2 avec CodeDeploy, sinon inutile.

