---
schema: 1
depot: onehumanbeing/esp32-iphone-agent
source_readme_sha: f102cafcc4b5cd8b
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# onehumanbeing/esp32-iphone-agent

> Agent IA qui pilote un vrai iPhone via une carte ESP32-S3 à 7 dollars, sans jailbreak ni ordinateur.

## Le problème
Automatiser un iPhone réel exige d'ordinaire un Mac, Xcode, le mode développeur et WebDriverAgent.

## Ce que ça fait vraiment
La carte reçoit l'écran en AirPlay (les yeux) et agit comme souris et clavier USB ou Bluetooth (les mains), avec AssistiveTouch. L'application Manina AI décode les images, lance un planificateur et un acteur, recalibre le pointeur et enregistre chaque exécution. Un serveur MCP `esp32agent` permet à Claude Code, Cursor ou Codex de piloter le téléphone.

## Comment c'est branché
```mermaid
flowchart LR
  IP["iPhone"] -->|"AirPlay"| ESP["ESP32-S3"]
  ESP -->|"USB / Bluetooth HID"| IP
  APP["App Manina AI (planner + actor)"] -->|"BLE"| ESP
  APP --> LLM["Modèle de vision (gratuit, Manina, compatible OpenAI)"]
```

## Essayer
```bash
claude mcp add esp32agent -- npx -y esp32agent mcp
npm i -g manina
npx @midscene/ios-esp32
```

## Coût et pièges
Carte Seeed XIAO ESP32S3 (environ 7 dollars) à acheter. Ligne d'IA gratuite partagée parfois saturée (503) ; l'API Locate coûte 0,0003 dollar par appel. Poids Manina-4B-HD sous licence de recherche non commerciale. Flux limité à 480×1040, 5 images par seconde.

## Ce que ce n'est pas
Pas une solution sans matériel ni sans compte : l'app et le modèle gratuit dépendent du service Manina. Le code de contrôle est MIT, pas les poids du modèle.

## Alternatives
boboabw/phone-agent : approche la plus proche selon le README, sans yeux AirPlay embarqués. VersaiOS : nécessite un ordinateur.

## Pour toi
À surveiller : démonstration originale d'agent mobile sans jailbreak, utile pour des tests d'interface, mais dépendant d'un service tiers.

