---
schema: 1
depot: sapthesh/Birthday
source_readme_sha: 6a6dd792071fe620
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# sapthesh/Birthday

> **Page web animée d'anniversaire à personnaliser avec un prénom.**

## Le problème
Envoyer un voeu d'anniversaire un peu plus travaillé qu'un message.

## Ce que ça fait vraiment
Une page unique joue une animation de gâteau et une musique.
Le prénom se change dans `index.html`.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> B["stylesheet.css"]
  A --> C["loading.css"]
  A --> D["effect.js"]
  E["cake.less"] --> B
  D --> F["hbd.mp3"]
  G["package.json"] --> A
```

## Essayer
```bash
git clone https://github.com/sapthesh/Birthday.git
cd Birthday
npm install
npm run server-node
```

## Coût et pièges
Gratuit (MIT).
La commande `python -m SimpleHTTPServer` du README est celle de Python 2.

## Ce que ce n'est pas
Pas un générateur en ligne.
Aucune personnalisation au-delà du code source.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : gadget festif sans intérêt technique pour ton profil.

