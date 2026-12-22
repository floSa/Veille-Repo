---
schema: 1
depot: ruzin/stenoai
source_readme_sha: 8cb88dc529dda446
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ruzin/stenoai

> **Bloc-notes de réunions** qui enregistre, transcrit et résume en local, pour professionnels.

## Le problème
Les outils de notes de réunion envoient l'audio dans le cloud, ce qui bloque les sujets confidentiels.

## Ce que ça fait vraiment
Capture micro et son système, transcrit avec Parakeet ou Whisper, résume via Ollama.
Sépare les locuteurs sur macOS, pose des questions sur les notes, exporte en Markdown.
Fournisseurs cloud facultatifs et skill `steno` pour les agents.

## Comment c'est branché
```mermaid
flowchart TD
  REND["app/renderer/"] --> REC["simple_recorder.py"]
  REC --> SRC["src/ transcription"]
  SRC --> DIA["diarize-sidecar"]
  REND --> AUD["native-audio-helper"]
  MCP["app/steno-mcp/"] --> SK["skills/steno/"]
```

## Essayer
```bash
git clone https://github.com/stenolabs/stenoai.git
cd stenoai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd app
npm install
npm start
```

## Coût et pièges
Modèles de plusieurs Go à télécharger ; build visé sur Apple Silicon.
Windows et Linux sont en alpha, non signés, avec résumé sur CPU sous Windows. Recueillir le consentement des participants.

## Ce que ce n'est pas
Ce n'est pas entièrement local si tu actives un modèle ou une transcription cloud.
La séparation acoustique des voix reste propre à macOS.

## Alternatives
Aucune citée comme remplaçante ; le skill `granola-to-steno` sert à migrer depuis Granola.

## Pour toi
À essayer sur un Mac, car la chaîne locale transcription puis LLM est utile et lisible pour un profil IA.

