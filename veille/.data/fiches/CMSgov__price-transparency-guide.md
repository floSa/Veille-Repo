---
schema: 1
depot: CMSgov/price-transparency-guide
source_readme_sha: 29802b8ff9c5ec98
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# CMSgov/price-transparency-guide

> **Schémas officiels américains** des fichiers de tarifs que les assureurs santé doivent publier.

## Le problème
Sans format commun, les tarifs négociés publiés par les assureurs sont inexploitables.

## Ce que ça fait vraiment
Définit les schémas des fichiers de tarifs en réseau, montants hors réseau et table des matières, avec nommage et mise à jour mensuelle.
Des exemples et un validateur accompagnent les schémas.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> IN["schemas/in-network-rates"]
  RD --> TC["schemas/table-of-contents"]
  EI["examples/in-network-rates"] --> IN
  ET["examples/table-of-contents"] --> TC
  SI["in-network-rates_spec.rb"] --> EI
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Le format du fichier des médicaments n'est pas encore fixé ; le validateur ne contrôle que le JSON et pas l'exactitude des données.

## Ce que ce n'est pas
Pas un jeu de données de prix : seulement les formats.
Gouvernance ici : agence publique, faute de valeur plus précise dans la liste.

## Alternatives
- CMSgov/hospital-price-transparency : pour les fichiers des hôpitaux.

## Pour toi
Ignorer : spécialisé santé américaine, à rouvrir seulement si tu ingères ces fichiers, qui sont un cas de gros volume.

