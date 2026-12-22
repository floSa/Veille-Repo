---
schema: 1
depot: actions/starter-workflows
source_readme_sha: 8f08f9447a99e709
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# actions/starter-workflows

> **Modèles officiels** de workflows GitHub Actions, proposés à la création d'un pipeline.

## Le problème
Écrire un premier pipeline CI/CD de zéro fait perdre du temps et introduit des erreurs de syntaxe.

## Ce que ça fait vraiment
Fournit des YAML classés : intégration continue, déploiement, automatisation, analyse de code, Pages.
Chaque modèle est accompagné d'un fichier de métadonnées `.properties.json`.
Des scripts valident les données et synchronisent vers GHES.

## Comment c'est branché
```mermaid
flowchart TD
  CI["ci/"] --> P["properties/*.json"]
  CS["code-scanning/"] --> P
  V["script/validate-data"] --> P
  S["script/sync-ghes"] --> CI
  DEP["deployments/"] --> UI["Interface Actions"]
  CI --> UI
```

## Essayer
Aucune commande documentée : ouvrir l'onglet « Actions » d'un dépôt et choisir un modèle.

## Coût et pièges
Compte GitHub requis ; les minutes d'exécution peuvent être facturées selon le plan.
Le dépôt n'accepte plus de contributions, seulement des correctifs de sécurité et de casses majeures.

## Ce que ce n'est pas
Pas des pipelines prêts pour la production : ce sont des points de départ.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller comme base de copie pour la CI d'un projet ML, à adapter et à mettre à jour.

