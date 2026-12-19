---
schema: 1
depot: netease-youdao/LobsterAI
source_readme_sha: f1114d1cecd32895
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# netease-youdao/LobsterAI

> Agent de bureau open source qui exécute des tâches sur ton ordinateur, pilotable depuis iOS, Android et HarmonyOS.

## Le problème
Un assistant qui s'arrête à une réponse ne lit pas tes fichiers, n'édite pas tes documents Office et ne se pilote pas à distance.

## Ce que ça fait vraiment
Application Electron (macOS, Windows) autour du runtime DeepSeek Harness embarqué : sessions longues avec presets de permission, navigateur intégré, édition de Word, Excel et PowerPoint, connecteurs MCP, planificateur SQLite et canaux de messagerie (WeChat, Feishu, Telegram, Discord…). Des applications mobiles natives du même dépôt servent de télécommande et d'approbation.

## Comment c'est branché
```mermaid
flowchart LR
  MOB["Apps iOS / Android / HarmonyOS"] -->|"HTTPS + WebSocket"| MAIN["Processus principal Electron"]
  UI["Renderer React"] <--> MAIN
  MAIN <--> DSH["Runtime DSH (dsh-bundles)"]
  DSH --> MOD["Modèles : intégrés, clés perso, locaux"]
  DSH --> TOOLS["Fichiers, shell, MCP, navigateur, Office"]
  IM["Canaux IM"] <--> DSH
```

## Essayer
```bash
git clone https://github.com/netease-youdao/LobsterAI.git
cd LobsterAI
npm install
npm run electron:dev
```

## Coût et pièges
Modèles intégrés après connexion, ou tes propres clés ou modèles locaux (Ollama, LM Studio). Compilation : Node.js 24.22.3 ou plus, npm 11.17 exact. La découverte d'appareils et le bureau à distance exigent un backend authentifié.

## Ce que ce n'est pas
Pas un simple client de chat : il exécute des commandes et agit sur tes fichiers sous permissions. La télémétrie amont est désactivée selon le README, à contrôler.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pile agent complète à étudier, mais le périmètre est large et orienté bureautique plutôt que données.

