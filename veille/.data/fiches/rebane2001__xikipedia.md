---
schema: 1
depot: rebane2001/xikipedia
source_readme_sha: 7518d4da8c73ffd6
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# rebane2001/xikipedia

> **Fil de type réseau social** sur Simple Wikipedia, avec recommandation locale, pour curieux des algorithmes.

## Le problème
On croit les fils de recommandation réservés au machine learning et aux données collectives.
Leur fonctionnement reste opaque.

## Ce que ça fait vraiment
Chaque article porte des catégories dont les scores évoluent selon défilement, likes et clics.
Sur 10 000 articles tirés au hasard, il choisit par pondération, maximum ou pur hasard.
Tout s'exécute en local et hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  PD["process_data.py"] --> DATA["smoldata.json.br"]
  DATA --> IDX["index.html"]
  IDX --> SW["sw.js"]
  SW --> DATA
  MAN["app.webmanifest"] --> IDX
```

## Essayer
Aucune commande documentée : le service est en ligne sur xikipedia.org.

## Coût et pièges
Gratuit. Le code est en AGPL-3.0, les données de Wikipedia relèvent d'une autre licence. Regénérer les données demande des dumps WikiMedia.

## Ce que ce n'est pas
Pas un système de recommandation collaboratif ni un modèle appris. C'est une démonstration à règles fixes.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller comme démonstration pédagogique d'une recommandation sans ML, utile comme référence de base avant un modèle.

