---
schema: 1
depot: Unity-Technologies/unity-agent-plugin
source_readme_sha: e7c16ae8413ecb5e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: surveiller
---

# Unity-Technologies/unity-agent-plugin

> **Plugin officiel Unity** pour agents de code, avec des compétences de développement de jeux.

## Le problème
Un agent de code connaît mal les pratiques à jour de Unity.

## Ce que ça fait vraiment
Fournit des compétences sur les paquets, l'interface, la physique, l'audio, le rendu URP, le multijoueur et la monétisation.
L'agent ne charge une compétence que si la demande le requiert.
Des scripts synchronisent les manifestes Claude et Codex.

## Comment c'est branché
```mermaid
flowchart TD
  META["plugin-metadata.json"] --> SYNC["sync-manifests.mts"]
  SYNC --> CL[".claude-plugin"]
  SYNC --> CDX[".codex-plugin"]
  CHK["check-skill-frontmatter.mjs"] --> SK["using-unity/SKILL.md"]
  SK --> REF["references"]
```

## Essayer
Aucune commande dans le README, qui renvoie au README complet.

## Coût et pièges
Demande un agent de code et Unity, dont certains services sont payants. Les compétences de monétisation poussent vers l'offre Unity.

## Ce que ce n'est pas
Pas un moteur ni un agent. Aucune mesure d'efficacité des compétences n'est fournie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : bon modèle d'organisation de compétences à chargement différé, à copier même sans faire de jeu.

