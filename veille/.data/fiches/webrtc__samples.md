---
schema: 1
depot: webrtc/samples
source_readme_sha: 0cd924d9e36c987c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# webrtc/samples

> **Exemples JavaScript** des API WebRTC, pour développeurs web de temps réel.

## Le problème
Les API WebRTC sont difficiles à prendre en main sans exemples qui tournent.

## Ce que ça fait vraiment
Chaque exemple a son dossier avec page, style et script : capture caméra et écran, connexion pair à pair, canaux de données, flux insérables.
Des tests webdriver les vérifient.
Tous sont consultables en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.html"] --> GUM["getusermedia/gum"]
  IDX --> PC1["peerconnection/pc1"]
  IDX --> DC["datachannel/basic"]
  GUM --> PC1
  PC1 --> INS["insertable-streams"]
  WD["test/webdriver.js"] --> PC1
```

## Essayer
```bash
npm install && npm start
```

## Coût et pièges
Gratuit. Node pour l'exécution locale ; les pages demandent l'accès à la caméra ou au micro. Les bugs d'API navigateur se signalent ailleurs.

## Ce que ce n'est pas
Pas une bibliothèque ni un serveur de signalisation prêt à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : référence utile pour un assistant vocal ou vidéo temps réel dans le navigateur.

