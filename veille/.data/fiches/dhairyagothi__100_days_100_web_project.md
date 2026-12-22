---
schema: 1
depot: dhairyagothi/100_days_100_web_project
source_readme_sha: 71ae208cfe9b187a
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# dhairyagothi/100_days_100_web_project

> **Collection de plus de deux cents mini projets web pour débutants en développement.**

## Le problème
Un débutant manque d'exemples petits et complets à lire et modifier.
Les tutoriels isolés ne donnent pas de progression.

## Ce que ça fait vraiment
Chaque projet (jeux, outils, composants, clones) vit dans un dossier sous `public`.
Un portail `index.html` les liste depuis `projects.json`, validé par un schéma.
Le tout est déployé sur Vercel et ouvert aux contributions.

## Comment c'est branché
```mermaid
flowchart TD
  PJ["projects.json"] --> IDX["index.html"]
  SCH["projects.schema.json"] --> PJ
  SCR["scripts"] --> PJ
  IDX --> PUB["public - mini projets"]
  IDX --> LRN["learning"]
  VER["vercel.json"] --> IDX
```

## Essayer
```bash
git clone https://github.com/dhairyagothi/100_days_100_web_project.git
cd 100_days_100_web_project
python -m http.server 8000
```

## Coût et pièges
Gratuit ; certains projets Node demandent leur propre README.
Qualité variable selon les contributeurs, et licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un cours structuré ni une bibliothèque de composants fiables.
Les projets étiquetés IA sont des démonstrations web.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : ce sont des exercices web d'apprentissage, sans apport pour la data ou le MLOps.

