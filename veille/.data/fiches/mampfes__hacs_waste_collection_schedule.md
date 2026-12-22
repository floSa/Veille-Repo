---
schema: 1
depot: mampfes/hacs_waste_collection_schedule
source_readme_sha: 9223cdba02beda6e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# mampfes/hacs_waste_collection_schedule

> Composant Home Assistant récupérant les calendriers de collecte des déchets.

## Le problème
Les dates de collecte sont publiées sur des sites différents, non intégrés à la domotique.

## Ce que ça fait vraiment
Interroge chaque jour des fournisseurs, lit des fichiers ICS ou génère des dates récurrentes.
Alimente le calendrier de Home Assistant.
Configurable par l'interface ou en YAML. Une préversion 3.0 réécrit les sources.

## Comment c'est branché
```mermaid
flowchart TD
  H["hacs.json"] --> CC["custom_components"]
  TR["default_translations.py"] --> CC
  CC --> DS["doc/source"]
  CC --> DI["doc/ics"]
  UP["update_docu_links.py"] --> RD["README.md"]
  TS["tests"] --> CC
```

## Essayer
Aucune commande : installer via HACS ou copier `waste_collection_schedule` dans `config/custom_components/`.

## Coût et pièges
Home Assistant requis. Une source peut casser si le site change. La 3.0 modifie des libellés.

## Ce que ce n'est pas
Pas un service autonome : un composant de Home Assistant.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : domotique, sans lien avec ton métier.

