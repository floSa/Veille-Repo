---
schema: 1
depot: Niko1221/Strata
source_readme_sha: abfabd82729151cd
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [GPU, beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Niko1221/Strata

> Application locale qui télécharge et sert des modèles de langage quantifiés sur ton GPU, sans compte.

## Le problème
Faire tourner un grand modèle chez soi demande de choisir une quantification adaptée à sa mémoire vidéo et de brancher ses outils.

## Ce que ça fait vraiment
Une appli bureau (Windows, Linux, macOS) et un terminal (`strata launch`) proposent des paquets de modèles dimensionnés par mémoire GPU : 12, 24 ou 32 Go de VRAM, ou RAM élevée pour les variantes Hy4-Flash. Le moteur adapté au GPU se télécharge au premier lancement. Des API compatibles OpenAI et Anthropic servent Claude Code, Codex CLI, OpenCode et d'autres via `strata connect`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  APP["Appli bureau ou strata launch"] --> ENG["Moteur selon le GPU"]
  HF["Paquets Hugging Face"] --> ENG
  ENG --> API["API compatible OpenAI et Anthropic"]
  API --> TOOLS["Claude Code, Codex CLI, OpenCode"]
```

## Essayer
```bash
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
strata launch
strata connect
```

## Coût et pièges
Logiciel gratuit, mais la machine compte : de 6 Go de VRAM ou un Mac de 16 Go pour démarrer, 12 à 32 Go pour les gros paquets. Plusieurs Go de modèles à télécharger. Le script d'installation est tiré d'une release : relis-le avant de l'exécuter.

## Ce que ce n'est pas
Pas un fournisseur de modèles : les poids viennent d'autres organisations. Les performances ne sont pas détaillées dans le README, renvoyées vers une page de benchmarks.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : intéressant pour tester des modèles locaux avec tes outils de code, mais projet jeune (2026) à un seul auteur apparent, avec de nombreuses issues ouvertes.

