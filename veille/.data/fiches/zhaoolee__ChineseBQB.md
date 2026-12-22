---
schema: 1
depot: zhaoolee/ChineseBQB
source_readme_sha: 1dff9a2094a944f0
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# zhaoolee/ChineseBQB

> **Collection d'autocollants** chinois classés par thème, avec index ouvert, pour messageries et curieux.

## Le problème
Retrouver et partager des autocollants chinois dispersés prend du temps.

## Ce que ça fait vraiment
Le README annonce 5871 images réparties en 114 catégories téléchargeables en ZIP.
Des scripts Python régénèrent le README et un site Hugo.
Un catalogue et un index d'images sont publiés comme données ouvertes.
Un sous-projet React ajoute du texte aux images, avec OCR et export GIF.

## Comment c'est branché
```mermaid
flowchart TD
  CAT["dossiers BQB"] --> UR["update_readme.py"]
  UR --> RD["README.md"]
  CAT --> BS["build_site.py"]
  BS --> VS["verify_site.py"]
  CAT --> PD["publish_downloads.py"]
  MA["maker/src/App.tsx"] --> OC["maker/src/lib/ocr.ts"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/zhaoolee/ChineseBQB
```

## Coût et pièges
Gratuit, mais dépôt d'images volumineux.
Aucune licence déclarée et images issues d'œuvres ou de personnalités : droits non garantis.

## Ce que ce n'est pas
Pas un jeu de données annoté et validé pour l'apprentissage, malgré la suggestion du README.
Certaines catégories sont politiques ou sensibles.

## Alternatives
- F-loat/ChineseBQB-client : mini-programme WeChat pour consulter la collection depuis le téléphone.

## Pour toi
Ignorer : le flou sur les droits d'image interdit de s'en servir comme corpus d'entraînement sérieux.

