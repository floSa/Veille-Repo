---
schema: 1
depot: EmptyLibra/Configure-Xray-with-VLESS-Reality-on-VPS-server
source_readme_sha: f5e06bad8c3d5466
ecrite_le: 2026-12-19
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# EmptyLibra/Configure-Xray-with-VLESS-Reality-on-VPS-server

> Guide en russe pour monter son propre serveur proxy Xray VLESS Reality sur un VPS, pour particuliers.

## Le problème
Accéder à des sites bloqués ou surveillés demande un tunnel personnel, difficile à configurer sans guide pas à pas.

## Ce que ça fait vraiment
Instruction (Markdown et PDF) en étapes : choisir et sécuriser un VPS, trouver un site de camouflage (scanner TLS fourni), installer le panneau 3X-UI, configurer VLESS Reality puis le client. Contient aussi des règles de routage, une bibliothèque d'articles et un schéma des méthodes de blocage.

## Comment c'est branché
```mermaid
flowchart TD
  R["Lecteur"] --> G["Guide VPS setup"]
  G --> S["VPS server"]
  G --> SC["RealiTLScanner"]
  SC --> CAM["Camouflage site"]
  G --> P["3X-UI panel"]
  P --> X["VLESS Reality"]
  X --> T["Configured tunnel"]
```

## Essayer
Aucune commande documentée dans le README : télécharger l'instruction (PDF ou fichier Markdown) depuis les Releases.

## Coût et pièges
Un VPS payant et un compte chez un hébergeur sont nécessaires. Le guide est écrit en russe. Le dernier commit date d'avril 2025.

## Ce que ce n'est pas
Pas un logiciel : un guide documentaire, avec un scanner annexe dans un dossier. Aucune licence déclarée. L'usage dépend du cadre légal local.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sujet réseau et vie privée sans rapport avec ta veille data / IA / MLOps, et ancien.

