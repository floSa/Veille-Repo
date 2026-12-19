---
schema: 1
depot: Priyanshu-byte-coder/devtrack
source_readme_sha: 94dc2ab2cc3b5245
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [Node, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# Priyanshu-byte-coder/devtrack

> Application web qui transforme l'activité GitHub en score, rang et classement mondial ludique.

## Le problème
Ton activité GitHub est difficile à résumer ou à montrer. DevTrack en fait une carte de joueur partageable.

## Ce que ça fait vraiment
Après connexion GitHub, calcule un score de 0 à 1000, un palier de Bronze à Légende, de l'XP et un rang global à partir de commits, PR et revues. Fournit des badges pour README, des duels entre amis et des récapitulatifs annuels. Une IA (Claude et Groq) génère un CV et une « personnalité de code ».

## Comment c'est branché
```mermaid
flowchart LR
    A["Navigateur"] --> B["Next.js 16"]
    B --> C["NextAuth : OAuth GitHub"]
    B --> D["Supabase PostgreSQL"]
    B --> E["API GitHub"]
    B --> F["Claude et Groq"]
    G["GitHub Actions : tâches planifiées"] --> D
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```bash
git clone https://github.com/Priyanshu-byte-coder/devtrack.git
cd devtrack
pnpm install
pnpm dev:demo
```

## Coût et pièges
Le mode démo tourne sans compte ni clé. Un déploiement réel demande un projet Supabase, une application OAuth GitHub et probablement des clés Anthropic et Groq. 147 issues ouvertes.

## Ce que ce n'est pas
Pas un outil de productivité ni de mesure fiable : c'est un jeu de classement. Le score dépend de formules propres au service.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est de la gamification de profil GitHub, sans valeur pour un travail data, IA ou MLOps.

