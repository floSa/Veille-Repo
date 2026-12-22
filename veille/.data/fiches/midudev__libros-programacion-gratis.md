---
schema: 1
depot: midudev/libros-programacion-gratis
source_readme_sha: 6caf55435cc6375c
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# midudev/libros-programacion-gratis

> **Catalogue de livres gratuits** de programmation en espagnol, avec site de consultation.

## Le problème
Les bonnes ressources gratuites en espagnol sont dispersées et les liens se périment.

## Ce que ça fait vraiment
Recense 308 ressources en 42 sections, dont IA et données, R et Python. La liste vit dans `library.ts` ; un site Astro l'affiche, convertit des PDF en EPUB et vérifie les liens.

## Comment c'est branché
```mermaid
flowchart TD
  LB["library.ts"] --> IX["index.astro"]
  CP["convert-pdfs-to-epub.mjs"] --> BK["public/books"]
  BK --> EM["epubManifest.json"]
  EM --> LE["pages leer"]
  CK["check-links.mjs"] --> LB
```

## Essayer
Aucune commande documentée : consulter librosgratis.dev ou le README.

## Coût et pièges
Gratuit. Aucune licence déclarée pour le dépôt, et chaque livre a la sienne. Certaines ressources sont anciennes.

## Ce que ce n'est pas
Ce n'est pas un cours ni une sélection classée par qualité. Une partie des contenus reste en anglais.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si tu lis l'espagnol ou formes un public hispanophone.

