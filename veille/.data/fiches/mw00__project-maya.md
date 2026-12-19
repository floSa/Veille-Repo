---
schema: 1
depot: mw00/project-maya
source_readme_sha: 2b6c05e44985ddd2
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [GPU, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# mw00/project-maya

> Fait tourner en local de très gros modèles MoE (GLM, DeepSeek, MiniMax) sur GPU grand public, avec experts déplacés entre VRAM, RAM et SSD.

## Le problème
Les modèles de plusieurs centaines de milliards de paramètres demandent un datacenter. Les quantifications génériques ne tiennent pas dans un PC.

## Ce que ça fait vraiment
Un moteur par modèle qui garde sur GPU les experts les plus utilisés par la conversation, le reste en RAM puis sur NVMe. Il mesure ta machine et se règle seul. API compatible OpenAI et Anthropic avec appels d'outils, jusqu'à huit requêtes simultanées sur certains modèles, chat et moniteur dans le navigateur. Quantifications maison mesurées contre l'original (précision de 97,7 à 99,2 % annoncée pour GLM-5.3-Flash). Débits rapportés par des utilisateurs, de 16 à 149 tokens/s selon le matériel.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[setup.sh] --> B[Téléchargement du modèle]
  A --> C[Compilation du moteur]
  C --> D[Moteur par modèle]
  D --> E[VRAM RAM NVMe]
  D --> F[API OpenAI Anthropic]
  D --> G[Chat et monitoring web]
```

## Essayer
```bash
git clone https://github.com/mw00/project-maya.git && cd project-maya
./setup.sh
./maya.sh --bench
```

## Coût et pièges
Gratuit, mais 40 à 340 Go de poids par modèle et 56 à 192 Go de mémoire (VRAM + RAM) selon le choix. Compilation au premier lancement. Les moteurs Qwen4 et Mistral 5 Nano sont sous une licence d'attribution maison, et chaque modèle garde sa propre licence. 421 issues ouvertes.

## Ce que ce n'est pas
Pas un service hébergé ni un entraîneur de modèles. Les chiffres de vitesse viennent d'utilisateurs, pas d'un banc officiel unique. Une variante « Derisked » réduit les refus par modification de poids, marquée expérimentale.

## Alternatives
Les GGUF d'unsloth sont proposés dans l'outil lui-même ; aucun autre dépôt concurrent n'est cité.

## Pour toi
À surveiller : très pertinent pour inférence locale de gros modèles, mais il demande un parc GPU sérieux et dépend d'un auteur unique et d'une licence à lire de près.

