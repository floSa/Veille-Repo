---
schema: 1
depot: andrewyng/openworker
source_readme_sha: cc51f4df92e1e0bf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: surveiller
---

# andrewyng/openworker

> **Assistant IA de bureau** avec approbations et bac à sable, et un SDK pour créer des agents.

## Le problème
Un agent qui agit sur fichiers et outils sans contrôle ni trace est risqué.

## Ce que ça fait vraiment
L'application produit des documents, relit du code, scanne la sécurité, agit via plus de 25 connecteurs et MCP, et se programme. Actions soumises à approbation, journalisées, isolables avec OpenShell. Modèles cloud ou locaux. Le SDK Harness repose sur un moteur Rust.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["surfaces/gui"] --> CW["coworker/"]
  CW --> PRV["coworker/providers"]
  CW --> CNX["coworker/connectors"]
  SDK["harness/typescript-sdk"] --> RT["harness/runtime Rust"]
  RT --> PG["store-postgres"]
  TS["tests/"] --> CW
```

## Essayer
```sh
npm install @openworkerai/harness-sdk
git clone https://github.com/andrewyng/openworker
cd openworker
bash packaging/setup_dev_env.sh
```

## Coût et pièges
Clé d'API à ta charge, sauf modèle local via Ollama. Depuis les sources : Python 3.10+, Node 20+, Rust pour la coque. La version Windows n'est pas signée. Un service cloud arbitre les connexions OAuth.

## Ce que ce n'est pas
Bêta ouverte, pas un produit stabilisé. Les verdicts du relecteur automatique sont des jugements, pas des garanties.

## Alternatives
- andrewyng/aisuite : la bibliothèque sous-jacente pour construire ton propre harnais.

## Pour toi
À surveiller comme référence d'architecture d'approbation et d'audit pour tes propres agents, tant que c'est en bêta.

