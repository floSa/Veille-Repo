---
schema: 1
depot: aws/agentcore-cli
source_readme_sha: f4155dd484d696e4
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, compte à créer]
cout: payant
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# aws/agentcore-cli

> **CLI et interface terminal pour créer, déployer et invoquer des agents sur Amazon Bedrock AgentCore.**

## Le problème
Appeler directement les API AgentCore demande plusieurs services, des rôles d'exécution et la gestion des réponses en flux.

## Ce que ça fait vraiment
Crée un projet décrit par `agentcore.json`, ajoute des agents gérés (Harness, en YAML) ou du code à soi (Runtime), et les déploie avec une application AWS CDK. Commandes pour invoquer, consulter journaux et traces, évaluer. Sortie JSON pour la CI ou un assistant de code.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/index.ts"] --> HAND["src/handlers"]
  HAND --> TUI["src/components"]
  HAND --> CORE["src/core"]
  CORE --> SCH["src/projectSchemas"]
  CORE --> IO["src/io"]
  SCR["scripts/build.ts"] --> IDX
```

## Essayer
```bash
npm install -g @aws/agentcore
agentcore create --name MyProject
cd MyProject
agentcore add harness --name MyAssistant
agentcore deploy
agentcore invoke --harness MyAssistant --prompt "Hey, what can you do for me?"
```

## Coût et pièges
Node 20.12+, identifiants AWS, `uv` pour les gabarits Python. Les ressources déployées et les appels de modèle sont facturés par AWS. Désinstaller l'ancien Starter Toolkit, qui utilise la même commande.

## Ce que ce n'est pas
Ce n'est pas un framework d'agents autonome ni un exécuteur hors AWS. `status` ignore les ressources ajoutées à la main dans la pile CDK.

## Alternatives
Aucune nommée comme dépôt dans le README.

## Pour toi
Surveiller, car c'est la voie directe pour industrialiser des agents si ton infrastructure est sur AWS, mais elle t'y attache.

