---
schema: 1
depot: fishjar/kiss-translator
source_readme_sha: 7928edcbcb4f77e5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# fishjar/kiss-translator

> **Extension et userscript de traduction bilingue de pages web et sous-titres.**

## Le problème
Lire des pages ou vidéos en langue étrangère oblige à copier-coller vers un traducteur.

## Ce que ça fait vraiment
Affiche original et traduction côte à côte, traduit champs de saisie, sélections et sous-titres YouTube. Moteurs au choix : Google, Microsoft, DeepL, LLM dont Ollama, ou IA intégrée de Chrome. Règles par site et synchronisation auto-hébergeable.

## Comment c'est branché
```mermaid
flowchart TD
  V["src/views"] --> BG["src/background.js"]
  BG --> PR["src/providers"]
  SUB["src/subtitle"] --> L["src/libs"]
  PR --> L
  LA["src/localAi"] --> L
```

## Essayer
```bash
git clone https://github.com/fishjar/kiss-translator.git
cd kiss-translator
pnpm install
pnpm build
```

## Coût et pièges
L'extension est gratuite ; les API payantes sont à votre charge. Avec Ollama, utiliser l'adresse compatible OpenAI et `OLLAMA_ORIGINS=*`.

## Ce que ce n'est pas
Pas un traducteur en soi : il envoie le texte au service choisi. La version userscript est plus limitée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pratique avec un modèle Ollama local pour lire de la documentation étrangère sans envoyer le texte à un tiers.

