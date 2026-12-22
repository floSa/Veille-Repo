---
schema: 1
depot: hayase-app/interface
source_readme_sha: 55cbe72ae8ed031a
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# hayase-app/interface

> **Interface SvelteKit** de Hayase, application de streaming d'anime par torrent.

## Le problème
Hayase a besoin d'une interface pour chercher, suivre et lire des contenus.

## Ce que ça fait vraiment
Les routes affichent accueil, recherche, lecteur et réglages.
Les composants et le lecteur appellent les modules anilist, auth et torrent.
Le projet déclare n'héberger aucun contenu.

## Comment c'est branché
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> APP["app routes"]
  APP --> UI["components/ui"]
  APP --> PLY["components/ui/player"]
  PLY --> MOD["modules"]
  SW["service-worker"] --> LAY
```

## Essayer
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Coût et pièges
Node 20 ou plus et `pnpm`.
La légalité du contenu téléchargé par torrent relève de l'utilisateur.

## Ce que ce n'est pas
Pas l'application complète, seulement ses composants d'interface.
Ni une source de contenu.

## Alternatives
Non documenté.

## Pour toi
À ignorer : frontend de loisir sans apport data ou IA, avec un risque juridique sur les contenus.

