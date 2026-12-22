---
schema: 1
depot: airbnb/synapse
source_readme_sha: ecf964198d70294f
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# airbnb/synapse

> **Démon** de découverte de services d'Airbnb, qui configure un proxy local sur chaque machine.

## Le problème
Dans le cloud, on ne peut pas reconfigurer le réseau pour basculer vers un serveur de secours, et le DNS converge lentement.

## Ce que ça fait vraiment
Observe des sources (Zookeeper, Docker, tags EC2, Marathon) pour trouver les serveurs disponibles.
Réécrit la configuration de HAProxy, ou de NGINX par greffon ; l'application parle à un port local.
Se rabat sur des serveurs par défaut si la découverte ne renvoie rien.

## Comment c'est branché
```mermaid
flowchart TD
  BN["bin/synapse"] --> LS["lib/synapse.rb"]
  SC["config/synapse.conf.json"] --> LS
  LS --> BA["lib/synapse/base.rb"]
  LS --> CG["config_generator.rb"]
  CG --> AT["atomic.rb"]
```

## Essayer
```bash
gem install synapse --install-dir /opt/smartstack/synapse --no-ri --no-rdoc
/opt/smartstack/synapse/bin/synapse --help
```

## Coût et pièges
Gratuit. Exige Ruby et HAProxy ou NGINX, plus la source de découverte.
Aucun push depuis octobre 2023 ; les options d'installation datent de Ruby 1.x.

## Ce que ce n'est pas
Pas un registre de services : il consomme les informations, il ne les enregistre pas.
Pas un proxy en soi.

## Alternatives
Aucune nommée dans le README hormis DNS round-robin, ELB et Zookeeper, jugés insuffisants.

## Pour toi
À ignorer : outil d'infrastructure ancien ; un nouveau déploiement MLOps s'appuie sur la découverte de l'orchestrateur.

