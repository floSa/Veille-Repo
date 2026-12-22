---
schema: 1
depot: pipipi-pikachu/PPTist
source_readme_sha: 737095a7b2c0ecb2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# pipipi-pikachu/PPTist

> **Éditeur de présentations web** proche de PowerPoint, à intégrer dans ses propres produits.

## Le problème
Construire un éditeur de diapositives dans une application web demande des mois.

## Ce que ça fait vraiment
Édite texte, images, formes, graphiques, tableaux, médias et formules, puis présente.
Importe (fidélité annoncée environ 85 %) et exporte en PPTX, JSON, images, PDF.
Génération IA à partir de gabarits, schéma de données documenté dans AI_PPT_SCHEMA.md.

## Comment c'est branché
```mermaid
flowchart TD
  ED["views/Editor"] --> CV["Editor/Canvas"]
  CV --> EL["components/element"]
  CV --> HK["hooks"]
  HK --> ST["store"]
  ED --> SV["services"]
  ED --> SC["views/Screen"]
```

## Essayer
```bash
npm install
npm run dev
```
Puis ouvrir http://127.0.0.1:5173/.

## Coût et pièges
Node 20 minimum. AGPL-3.0 : code à publier, même en service web, ou licence commerciale payante.
Le modèle d'IA et le backend sont à fournir.

## Ce que ce n'est pas
Pas un service prêt à l'emploi ni un générateur IA complet. L'aller-retour PPTX n'est pas sans perte.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : base sérieuse pour éditer des decks produits par un LLM, si l'AGPL te convient.

