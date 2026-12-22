---
schema: 1
depot: dnhkng/GlaDOS
source_readme_sha: 9d2d9e66c1f73495
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [version de Python, GPU, beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# dnhkng/GlaDOS

> **Assistant vocal local** à la voix de GLaDOS, avec mémoire, vision et outils MCP, pour bidouilleurs IA.

## Le problème
Assembler voix, modèle, mémoire, vision et outils en un assistant réactif qui sait aussi se taire est un chantier.

## Ce que ça fait vraiment
Détection de voix, audio direct vers Gemma 4 E4B ou transcription Parakeet, synthèse vocale, console web. Des cœurs autonomes (émotion, mémoire, vision, recherche) publient des observations qu'un cœur d'autonomie juge avant de parler. Routage par probabilités de tokens et outils MCP, dont Home Assistant.

## Comment c'est branché
```mermaid
flowchart TD
  vad["audio_io/vad.py"] --> engine["core/engine.py"]
  engine --> llm["core/llm_processor.py"]
  llm --> route["core/routing.py"]
  llm --> tools["core/tool_executor.py"]
  tools --> mcp["mcp/manager.py"]
  bus["autonomy/event_bus.py"] --> llm
  engine --> tts["TTS/tts_glados.py"]
```

## Essayer
```bash
git clone https://github.com/dnhkng/GLaDOS.git
cd GLaDOS
python scripts/install.py
bash scripts/run_llamacpp.sh
uv run --no-sync glados webapp --config configs/glados_webapp_config.yaml
```

## Coût et pièges
Python 3.12+, un `llama-server` CUDA à installer séparément et deux fichiers GGUF à télécharger à la main. La recherche passe par Exa, un service externe ; `allowed_hosts` n'est pas une authentification.

## Ce que ce n'est pas
Pas un produit clé en main : macOS est expérimental, les performances AMD restent à valider et aucune latence fixe n'est promise.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : le routage à un token et l'ordonnanceur d'inférence partagé sont de bonnes idées à reprendre pour un agent local.

