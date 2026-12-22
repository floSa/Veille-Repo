---
schema: 1
depot: anushkasark08/The-Lighthouse
source_readme_sha: 8cf21be66d3b037d
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# anushkasark08/The-Lighthouse

> **Application MERN de restaurant** avec carte en temps réel et réservation, projet d'apprentissage contributif.

## Le problème
Un client réserve sans savoir quels plats sont disponibles le soir même.
Une carte statique exige un développeur pour être modifiée.

## Ce que ça fait vraiment
L'administrateur active ou désactive chaque plat depuis un tableau de bord.
Profils alimentaires enregistrés, assistant de réservation en quatre étapes avec aperçu de la carte.
Authentification JWT à trois rôles et avis clients.

## Comment c'est branché
```mermaid
flowchart TD
  FSRC["frontend/src"] --> SRV["backend/server.js"]
  SRV --> BSRC["backend/src"]
  ENV["backend/.env.example"] --> SRV
  IDX["index.html statique"] --> JS["script.js"]
  FSRC --> LOC["locales en, hi, gu"]
```

## Essayer
```bash
cd backend
cp .env.example .env
npm install
npm run seed
npm run dev
cd ../frontend
npm install
npm run dev
```

## Coût et pièges
Node 18 et MongoDB (local ou Atlas). Comptes de démonstration au mot de passe public : à supprimer avant toute mise en ligne.

## Ce que ce n'est pas
Ce n'est pas un système de caisse ni de paiement : le paiement figure dans les évolutions.
Ce n'est pas un produit exploité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet web de démonstration, sans composant data ni IA.

