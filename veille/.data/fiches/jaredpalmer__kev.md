---
schema: 1
depot: jaredpalmer/kev
source_readme_sha: 3cf0070beffab7dd
ecrite_le: 2026-12-19
nature: modèle
deploiement: autre
prerequis: [version de Python, GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# jaredpalmer/kev

> Petits modèles de décision (oui/non, choix, note) à entraîner et servir soi-même, compatibles API Jev.

## Le problème
Classer un texte (routage de tickets, urgence) avec un LLM hébergé coûte à chaque appel et ne donne pas de probabilités calibrées.

## Ce que ça fait vraiment
Quatre tailles (0,8B, 4B, 9B, 27B) construites sur Qwen. Une requête pose plusieurs questions indépendantes sur un même texte et renvoie des probabilités calibrées. Le serveur local imite l'API System One de TypeSafe. Un fine-tuning sur tes exemples est documenté, et un déploiement sur Modal.

## Comment c'est branché
```mermaid
flowchart TD
  A["Client (SDK TypeSafe ou curl)"] --> B["kev.serve /v1/systemone"]
  B --> C["Base Qwen + adaptateur LoRA"]
  C --> D["Tête pointeur"]
  D --> E["Probabilités calibrées"]
  F["kev.train"] --> C
```

## Essayer
```bash
git clone https://github.com/jaredpalmer/kev.git && cd kev
uv sync --extra serve
uv run --extra serve python -m kev.serve --run jaredpalmer/kev-4b --port 8009
```

## Coût et pièges
Python 3.12 ou 3.13 et uv ; GPU conseillé (CUDA ou Apple Silicon). Ne pas faire `pip install kev` : c'est un autre paquet. Le déploiement Modal est facturé (environ 1 $ pour un entraînement 4B sur H100, d'après le README).

## Ce que ce n'est pas
Pas un LLM de conversation. Le 27B ne tient que sur une carte de 80 Go. Au-delà de 8 192 tokens, les petits modèles perdent en précision.

## Alternatives
Jev (hébergé par TypeSafe) : un peu plus précis, mais payant et fermé.

## Pour toi
Surveiller : très pertinent pour de la classification calibrée en local, mais très récent (créé en septembre 2026) et porté par une seule personne.

