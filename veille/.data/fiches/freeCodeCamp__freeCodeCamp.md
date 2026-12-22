---
schema: 1
depot: freeCodeCamp/freeCodeCamp
source_readme_sha: 2bee61c3dce3bbf0
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# freeCodeCamp/freeCodeCamp

> **Plateforme d'apprentissage gratuite** du code, avec exercices interactifs et certifications, pour adultes en reconversion.

## Le problème
Apprendre à programmer demande un parcours ordonné, de la pratique immédiate et une preuve de niveau, souvent réservés à des formations payantes.

## Ce que ça fait vraiment
Le dépôt contient le code et le programme de freeCodeCamp.org : leçons, ateliers, quiz, projets et examens.
Certifications en web, JavaScript, Python, bases de données relationnelles, back-end et API, plus des parcours de langues en bêta.
Le client exécute le Python dans un worker du navigateur ; une API gère authentification, défis, examens, certificats et dons.

## Comment c'est branché
```mermaid
flowchart TD
  curriculum["file-handler.ts : programme"] --> lesson["show.tsx : leçons"]
  learner(("Learner")) --> lesson
  lesson --> python["python-worker.ts"]
  server["server.ts"] --> app["app.ts"]
  app --> challenge["challenge.ts"]
  app --> cert["certificate.ts"]
  app --> db[("prisma.ts")]
```

## Essayer
Aucune commande documentée dans le README : le service tourne en ligne sur freeCodeCamp.org.

## Coût et pièges
Gratuit, financé par des dons. Chaque certification impose 5 projets puis un examen ; le plagiat entraîne la révocation.

## Ce que ce n'est pas
Ce n'est pas un moteur de formation clé en main à installer pour son équipe : le README n'explique pas l'auto-hébergement. Le programme data et machine learning n'y est pas détaillé.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Utile pour une remise à niveau en Python, SQL ou API, ou à recommander à un débutant ; trop introductif pour faire progresser un profil MLOps confirmé.

