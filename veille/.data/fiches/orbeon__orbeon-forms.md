---
schema: 1
depot: orbeon/orbeon-forms
source_readme_sha: cf7ed66d2fd44a93
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# orbeon/orbeon-forms

> **Constructeur et moteur de formulaires web complexes pour organisations, auto-hébergé ou en cloud.**

## Le problème
Gérer beaucoup de formulaires réglementés avec du code sur mesure coûte cher à maintenir.
Les outils de sondage ponctuels ne couvrent ni contrôle d'accès, ni versions, ni PDF.

## Ce que ça fait vraiment
Form Builder crée les formulaires dans le navigateur, Form Runner les exécute avec validation, pièces jointes et pages multiples.
Le moteur XForms en Scala compile et exécute les définitions, avec un client JavaScript.
Il produit PDF et Excel et s'intègre par services HTTP, bases de données et API Java ou JavaScript.

## Comment c'est branché
```mermaid
flowchart TD
  XA["xforms-analysis"] --> XC["xforms-compiler"]
  XC --> XR["xforms-runtime"]
  XR --> XW["xforms-web - client JS"]
  XR --> FR["form-runner"]
  FR --> FB["form-builder"]
  FR --> WAR["orbeon-war"]
  DOCK["docker/ - images Tomcat"] --> WAR
```

## Essayer
Aucune commande documentée dans le README : démo en ligne, image Docker de l'édition PE avec licence d'essai, ou déploiement dans un conteneur de servlets comme Tomcat.

## Coût et pièges
L'édition communautaire est libre mais auto-supportée ; la version professionnelle est payante.
Il faut exploiter un conteneur de servlets Java et une base de données.

## Ce que ce n'est pas
Pas un outil de sondage léger, et pas entièrement libre : des fonctions avancées sont réservées à l'édition PE.
La démo est publique : n'y saisir aucune donnée privée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer en profil IA : la collecte de formulaires en Java n'aide que si un projet métier l'exige.

