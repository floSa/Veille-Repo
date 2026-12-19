---
schema: 1
depot: thewca/worldcubeassociation.org
source_readme_sha: 9a8266b75b00b62d
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# thewca/worldcubeassociation.org

> Code complet du site de la World Cube Association, pour contributeurs et curieux de son fonctionnement.

## Le problème
Une fédération sportive mondiale (speedcubing) doit gérer ses compétitions et ses résultats sur un site unique.

## Ce que ça fait vraiment
C'est le code qui fait tourner worldcubeassociation.org. Le README ne décrit ni la pile ni l'architecture : il renvoie à des guides (lancer en local, API non officielle, OAuth) et fixe une politique sur l'usage des LLM dans les contributions (divulgation obligatoire, PR rejetée si mal comprise).

## Comment c'est branché

```mermaid
flowchart TD
  A["Site WCA"] --> B["Guide: lancement local"]
  A --> C["API non officielle"]
  A --> D["OAuth, écriture"]
  A --> E["Guide de contribution"]
```

Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
Aucune commande documentée dans le README : il renvoie au guide « Running the website locally ».

## Coût et pièges
Gratuit. 784 issues ouvertes : projet vivant mais chargé. Les détails d'installation sont hors README.

## Ce que ce n'est pas
Ce n'est ni une bibliothèque réutilisable ni un outil général. L'API non officielle citée n'est pas maintenue par l'équipe du site.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : site communautaire très spécifique ; seule la politique LLM pour contributeurs peut inspirer un projet.

