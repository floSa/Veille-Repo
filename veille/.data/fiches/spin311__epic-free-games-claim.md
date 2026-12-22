---
schema: 1
depot: spin311/epic-free-games-claim
source_readme_sha: 27b637243e5bfc68
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# spin311/epic-free-games-claim

> **Extension navigateur** qui réclame les jeux gratuits des boutiques, pour les joueurs.

## Le problème
Les offres gratuites expirent si on oublie de les réclamer.

## Ce que ça fait vraiment
Vérifie Epic, Steam, GOG, IndieGala et Prime Gaming selon un planning.
Clique les boutons de réclamation avec les sessions déjà ouvertes.
Garde réglages et codes dans le navigateur ; 17 langues.

## Comment c'est branché
```mermaid
flowchart TD
  BG["background.ts"] --> SC["scheduling.ts"]
  BG --> CS["epic et steam content.ts"]
  CS --> EG["epicGames.ts"]
  EG --> CH["claimHistory.ts"]
  APP["popup/App.tsx"] --> HK["hooks useStorage"]
  HK --> BG
```

## Essayer
```bash
git clone https://github.com/spin311/epic-free-games-claim.git
cd epic-free-games-claim/wxt-dev-wxt
npm install
npm run build
```

## Coût et pièges
Node 20 pour compiler. Ne réclame que si le navigateur tourne ; Prime Gaming exige Amazon Prime. La désinstallation ouvre une page de retour avec version et navigateur.

## Ce que ce n'est pas
Pas un outil serveur : Epic bloque les navigateurs sans interface.
Les boutiques peuvent changer leurs pages à tout moment.

## Alternatives
vogler/free-games-claimer : en ligne de commande, Node ou Docker, fait pour un serveur.

## Pour toi
À ignorer : confort de joueur, sans intérêt professionnel.

