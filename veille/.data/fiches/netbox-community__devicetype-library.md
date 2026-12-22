---
schema: 1
depot: netbox-community/devicetype-library
source_readme_sha: 10be247dfcf0438a
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# netbox-community/devicetype-library

> **Définitions YAML** de matériels réseau par fabricant, pour alimenter un inventaire NetBox.

## Le problème
Saisir à la main chaque modèle d'équipement, avec ses ports et sa hauteur, est long et source d'erreurs.

## Ce que ça fait vraiment
Un fichier YAML décrit chaque type d'équipement, de module ou de baie.
Les champs obligatoires (fabricant, modèle, slug, hauteur) et les composants sont contrôlés par des schémas.
Pytest, pre-commit et GitHub Actions valident les contributions ; des images de façade accompagnent certains modèles.

## Comment c'est branché
```mermaid
flowchart TD
  A["device-types"] --> S["schema/devicetype.json"]
  B["module-types"] --> S
  C["rack-types"] --> S
  E["elevation-images"] --> A
  S --> T["tests/definitions_test.py"]
  H[".pre-commit-config.yaml"] --> T
  J["scripts/fix-slugs.py"] --> A
```

## Essayer
```bash
python3 -m venv venv
pip install -r requirements.txt
pre-commit install
```
Ces commandes servent à contribuer ; l'import dans NetBox se fait avec le script Device-Type-Library-Import.

## Coût et pièges
Gratuit (CC0), mais il faut une instance NetBox. L'exemple de module du README écrit `attribute_date` là où le champ annoncé est `attribute_data`.

## Ce que ce n'est pas
Pas un outil d'inventaire ni une découverte réseau : seulement des gabarits. La couverture dépend des contributions.

## Alternatives
- netbox-community/Device-Type-Library-Import : complément pour importer, pas un remplaçant.

## Pour toi
Sans objet hors gestion d'infrastructure réseau ; utile comme jeu de données structuré seulement si tu modélises du matériel.

