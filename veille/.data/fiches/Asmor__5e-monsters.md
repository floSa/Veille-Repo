---
schema: 1
depot: Asmor/5e-monsters
source_readme_sha: ae29edf6828111d0
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Asmor/5e-monsters

> **Constructeur de rencontres** D&D 5e (Kobold Fight Club), pour maîtres de jeu.

## Le problème
Équilibrer une rencontre et retrouver les monstres dans plusieurs livres prend du temps à la table.

## Ce que ça fait vraiment
Application AngularJS avec écrans de construction de rencontre, suivi de combat et joueurs.
Charge les monstres depuis des feuilles Google et sauvegarde l'état localement.
Accepte du contenu personnel via une feuille Google publiée sur le web.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> B["app/app.module.js"]
  B --> C["app/app.routes.js"]
  C --> D["app/encounter-builder"]
  C --> E["app/battle-tracker"]
  D --> F["monsters.service.js"]
  F --> G["sheet-loader.service.js"]
  D --> H["encounter.service.js"]
```

## Essayer
```bash
npm install
npm run start
npm run build-css
```

## Coût et pièges
Gratuit. Le contenu personnel demande un compte Google.
Le mainteneur n'accepte plus le contenu soumis par les utilisateurs.

## Ce que ce n'est pas
Ce n'est pas une source de règles officielles, ni un projet actif : dernier push en 2022.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors champ professionnel, à ignorer sauf si tu mènes des parties de D&D.

