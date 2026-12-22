---
schema: 1
depot: jobbole/awesome-python-cn
source_readme_sha: b737bdd40dcdb68a
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# jobbole/awesome-python-cn

> **Liste** en chinois de bibliothèques Python classées par catégorie.

## Le problème
Trouver une bibliothèque pour un besoin précis dans l'écosystème Python prend du temps.

## Ce que ça fait vraiment
Un long README classe des bibliothèques : environnements, NLP, images, web, bases de données, sérialisation.
Chaque entrée porte une description d'une ligne en chinois.
`mkdocs.yml` et un Makefile permettent d'en faire un site.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> M["mkdocs.yml"]
  D["docs/.gitkeep"] --> M
  M --> K["Makefile"]
  L["LICENSE"] --> R
  G[".gitignore"] --> K
```

## Essayer
Aucune commande documentée : on lit la liste.

## Coût et pièges
Gratuit. Licence à vérifier. Dernier push en août 2022.

## Ce que ce n'est pas
Pas un comparatif ni un classement de qualité.
Des entrées sont périmées (PyCrypto, youtube-dl, entre autres à vérifier) et certaines sont en double.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Liste figée et en chinois : préfère une liste maintenue, celle-ci n'apporte rien pour un choix actuel.

