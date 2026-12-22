---
schema: 1
depot: opentiny/tiny-engine
source_readme_sha: 6451fe5df11b46b1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# opentiny/tiny-engine

> **Moteur low-code** pour construire sa propre plateforme de création visuelle d'applications web.

## Le problème
Bâtir un éditeur visuel d'interfaces depuis zéro demande un canevas, des panneaux et un générateur de code.

## Ce que ça fait vraiment
Assemble canevas, greffons, barres d'outils et panneaux de propriétés en un éditeur.
Génère du code source déployable sans dépendre du moteur.
Accepte composants tiers et extensions, et intègre des fonctions LLM.
Un serveur factice sert de backend local, un backend Java existe à part.

## Comment c'est branché
```mermaid
flowchart TD
  DEMO["designer-demo"] --> CAN["packages/canvas"]
  DEMO --> PLG["packages/plugins"]
  DEMO --> SET["packages/settings"]
  PLG --> CAN
  SET --> CAN
  CAN --> GEN["packages/vue-generator"]
  DEMO --> MOCK["mockServer"]
```

## Essayer
```bash
npm install -g pnpm
npx @opentiny/tiny-engine-cli@latest create-platform <name>
cd <name>
pnpm install
pnpm dev
```

## Coût et pièges
Node 18 et pnpm 9 ou plus. Le serveur factice ne couvre que les bases : le backend complet est en Java.
La configuration des fonctions LLM est non documentée dans le README.

## Ce que ce n'est pas
Ce n'est pas une application low-code prête pour l'utilisateur final, mais un socle pour en bâtir une.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu dois fournir un constructeur d'interfaces métier, sinon trop orienté front Vue.

