---
schema: 1
depot: Xyphyn/photon
source_readme_sha: 0d06becb6883098e
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Xyphyn/photon

> Client web SvelteKit pour Lemmy et PieFed, à héberger soi-même.

## Le problème
L'interface par défaut de Lemmy est plus lourde et moins confortable.

## Ce que ça fait vraiment
Interface multi-comptes à défilement infini, traduite et personnalisable.
Un client API unique délègue à l'adaptateur Lemmy ou PieFed.
Capacitor l'emballe pour Android.

## Comment c'est branché
```mermaid
flowchart TD
  RL["routes/+layout.svelte"] --> RP["page post"]
  RP --> FP["feature/post/Post.svelte"]
  FP --> CL["api/client.svelte.ts"]
  CL --> LA["lemmy/adapter.ts"]
  CL --> PA["piefed/adapter.ts"]
  CAP["capacitor.config.ts"] --> RL
```

## Essayer
```bash
docker run -p 8080:3000 ghcr.io/xyphyn/photon:latest
git clone https://github.com/xyphyn/photon && cd photon
bun install
ADAPTER=bun bun run build
```

## Coût et pièges
Il faut une instance Lemmy ou PieFed existante. En cas de souci avec Bun, une image `-node` existe.

## Ce que ce n'est pas
Ce n'est pas un serveur fédéré : seulement une interface.

## Alternatives
- lemmy-ui : l'interface d'origine, pour rester sur l'officiel.

## Pour toi
À ignorer : client de forum fédéré, hors data et IA.

