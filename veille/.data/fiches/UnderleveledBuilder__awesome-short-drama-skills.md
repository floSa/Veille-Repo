---
schema: 1
depot: UnderleveledBuilder/awesome-short-drama-skills
source_readme_sha: f667745760097b88
ecrite_le: 2026-12-19
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# UnderleveledBuilder/awesome-short-drama-skills

> Liste chinoise de skills d'agents pour écrire, découper et filmer des courts dramas par IA.

## Le problème
Il existe plus de cent skills de scénario, storyboard et prompts vidéo, sans moyen de savoir lesquels sont fiables ni lesquels s'enchaînent.

## Ce que ça fait vraiment
Un catalogue de 121 skills et 16 plateformes, classés par type, étape de création et modèle vidéo (Seedance, MiniMax H3, Kling…). Trois séries d'essais comparent des skills par duel à l'aveugle, jugés par deux modèles (Opus et GPT), avec limites écrites : un seul modèle testé, un seul prompt par série, désaccords entre juges. Un skill « short-drama-skill-finder » aide à choisir.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Liste de skills] --> B[Par type]
  A --> C[Par étape]
  A --> D[Par modèle vidéo]
  A --> E[evals duels aveugles]
  A --> F[skill-finder]
```

## Essayer
```bash
npx skills add UnderleveledBuilder/awesome-short-drama-skills
```

## Coût et pièges
Gratuit, mais README en chinois et skills tiers à lire avant installation (« vérifié » veut dire catalogué, pas testé). Certains ciblent des vidéos payantes. Le mainteneur dirige aussi vers son site de scénarios à crédits.

## Ce que ce n'est pas
Pas un outil de production : une liste. Les classements sont ceux de deux juges IA, sur un modèle et un thème.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer pour l'usage : domaine du court drama chinois ; seule la méthode d'évaluation par duels à l'aveugle (dossier evals/) peut t'inspirer pour comparer des skills.

