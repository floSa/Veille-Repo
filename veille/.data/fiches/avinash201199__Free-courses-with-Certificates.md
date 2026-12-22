---
schema: 1
depot: avinash201199/Free-courses-with-Certificates
source_readme_sha: edaaf12fbf4d565a
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# avinash201199/Free-courses-with-Certificates

> **Liste de cours gratuits** avec certificat, publiée aussi sous forme de site web.

## Le problème
Trouver des cours gratuits qui délivrent un certificat demande de fouiller de nombreux sites.

## Ce que ça fait vraiment
Un site React construit avec Vite affiche des cours tirés d'un fichier JSON, filtrables par catégorie, avec favoris, thème et assistant Gemini.

## Comment c'est branché
```mermaid
flowchart TD
  HT["index.html"] --> MJ["src/main.jsx"]
  MJ --> AP["src/App.jsx"]
  AP --> LY["Layout.jsx"]
  LY --> AL["allcourse.jsx"]
  AL --> JS["allcourses.json"]
  AL --> CF["CategoryFilter.jsx"]
  AP --> GM["geminiClient.js"]
```

## Essayer
Aucune commande documentée ; consulter le site lié depuis le README.

## Coût et pièges
Les conditions de gratuité des certificats dépendent de chaque fournisseur et peuvent avoir changé. Dernier push il y a plus d'un an.

## Ce que ce n'est pas
Ni un organisme de formation ni une sélection évaluée : la qualité des cours n'est pas jugée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : les certificats généralistes pèsent peu face à des projets concrets en data et IA.

