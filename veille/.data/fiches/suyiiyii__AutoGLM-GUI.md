---
schema: 1
depot: suyiiyii/AutoGLM-GUI
source_readme_sha: 6e950230b7e84750
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [clé d'API, service tiers, version de Python]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# suyiiyii/AutoGLM-GUI

> **Interface d'automatisation** d'Android par modèles de vision, avec planification et serveur MCP.

## Le problème
Les tâches répétitives sur mobile n'ont pas d'API.
Les modèles agents de téléphone demandent une interface pour les piloter et les suivre.

## Ce que ça fait vraiment
Un agent reçoit une consigne en langage naturel et agit par ADB, avec écran retransmis par scrcpy.
Il gère plusieurs appareils, tâches cron, historique SQLite, workflows et un mode planificateur plus exécutant.
Il expose `chat` et `list_devices` en MCP.

## Comment c'est branché
```mermaid
flowchart TD
  UI["routes/chat.tsx"] --> SRV["server.py"]
  SRV --> TM["task_manager.py"]
  SCH["scheduler_manager.py"] --> TM
  TM --> FAC["agents/factory.py"]
  FAC --> GLM["glm/async_agent.py"]
  GLM --> ADB["adb/device.py"]
```

## Essayer
```bash
pip install autoglm-gui
autoglm-gui --base-url http://localhost:8080/v1
uvx autoglm-gui --base-url http://localhost:8080/v1
```

## Coût et pièges
Il faut un appareil Android et une API compatible OpenAI, payante ou auto-hébergée par vLLM ou SGLang. Les captures d'écran partent vers ce modèle. L'image Docker recommande le réseau `host`.

## Ce que ce n'est pas
Pas une automatisation déterministe : l'agent peut se tromper, y compris sur un achat.
La documentation est surtout en chinois.

## Alternatives
- Open-AutoGLM : la base dont il part, à préférer pour le modèle sans interface.

## Pour toi
À surveiller pour tester des agents mobiles et leur intégration MCP, sans le brancher sur des comptes sensibles.

