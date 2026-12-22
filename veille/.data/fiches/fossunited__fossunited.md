---
schema: 1
depot: fossunited/fossunited
source_readme_sha: 1a9b0806d15f17da
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# fossunited/fossunited

> **Code du site et de la plateforme communautaire FOSS United, bâtis sur Frappe.**

## Le problème
Gérer chapitres locaux et hackathons d'une communauté demande un outil dédié.
Le README n'en dit pas plus.

## Ce que ça fait vraiment
Application Frappe dont les doctypes portent la logique métier.
Des modules couvrent les chapitres locaux et les hackathons.
Les pages du site et un tableau de bord Vue les consomment ; une collection Bruno teste l'API.

## Comment c'est branché
```mermaid
flowchart TD
  H["fossunited/handlers.py"] --> DT["fossunited/fossunited"]
  DT --> CH["fossunited/chapters"]
  DT --> HA["fossunited/foss_hackathon"]
  DT --> WWW["fossunited/www"]
  DASH["dashboard/src"] --> DT
  BRU["bruno-collection/api"] --> DT
```

## Essayer
```bash
uv add pre-commit
pre-commit install
```
L'installation complète est renvoyée au guide de développement, non reproduit dans le README.

## Coût et pièges
Il faut monter un environnement Frappe. L'AGPL impose de publier les modifications d'un service exposé.

## Ce que ce n'est pas
Ce n'est pas un produit générique de gestion de communauté.
Il est conçu pour les besoins de FOSS United.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : plateforme propre à une association, sans apport pour un profil data ou IA.

