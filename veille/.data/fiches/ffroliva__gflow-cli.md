---
schema: 1
depot: ffroliva/gflow-cli
source_readme_sha: 219d2bd41362522f
ecrite_le: 2026-12-19
nature: outil
deploiement: pip
prerequis: [compte à créer, version de Python, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique, télémétrie]
verdict: surveiller
---

# ffroliva/gflow-cli

> Serveur MCP et ligne de commande qui automatisent Google Flow pour générer vidéos Veo et images.

## Le problème
Google Flow se pilote par une interface web, impraticable pour des agents ou des scripts.

## Ce que ça fait vraiment
Le navigateur ne sert qu'à produire le jeton reCAPTCHA ; ensuite les requêtes partent en HTTP direct. 39 outils MCP et plus de 70 commandes : vidéo (Veo 3.1, Omni), images (Nano Banana), prolongation, upscale, personnages, lots. Mode `--no-spend` qui retire les outils payants.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Agent / terminal"] --> B["gflow (CLI + MCP)"]
  B --> C["Navigateur headless : jeton reCAPTCHA"]
  B --> D["HTTP direct vers Flow"]
  D --> E["Vidéos / images"]
```

## Essayer
```bash
uv tool install gflow-cli
uv tool run --from gflow-cli playwright install chromium
gflow auth login --browser chrome
gflow mcp setup
gflow image t2i "a hot air balloon over Tokyo at sunrise"
```

## Coût et pièges
Compte Google avec accès à Flow, Chrome, Python 3.11+. La vidéo consomme tes crédits Flow ; les images, un quota quotidien. Projet indépendant, non affilié à Google : vérifier les conditions d'usage pour ton compte. Une télémétrie hebdomadaire existe. Le README fourni est tronqué.

## Ce que ce n'est pas
Pas une API officielle de Google. Plusieurs commandes exigent encore une fenêtre de navigateur visible. Mesures de transport faites sous Windows seulement.

## Alternatives
GTAI-1/flow-mcp, ByteLandTechnology/flow-mcp, kodelyx/flow-agent, swissmarley/gflow-cli et crisng95/flowkit, comparés dans le README.

## Pour toi
À surveiller : pratique pour brancher Veo à un agent, mais fragile (dépend d'une interface Google non officielle) et risqué pour ton compte.

