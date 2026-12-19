---
schema: 1
depot: yaml/yaml-test-suite
source_readme_sha: 50d12ce9ce1f9a9b
ecrite_le: 2026-12-19
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# yaml/yaml-test-suite

> Jeu de cas de test officiel pour vérifier qu'un analyseur YAML lit et écrit correctement.

## Le problème
Chaque bibliothèque YAML interprète la spécification à sa façon, avec des bogues subtils sur les cas limites.

## Ce que ça fait vraiment
Chaque cas est un fichier `src/*.yaml` : entrée, sortie canonique, JSON équivalent, flux d'événements, erreur attendue. Des scripts de `bin/` les convertissent en dossiers de données ou en TestML, via le Makefile. Les versions publiées viennent de la branche `data`. Plus de quinze analyseurs l'utilisent (libyaml, rapidyaml, SnakeYAML Engine, etc.).

## Comment c'est branché

```mermaid
flowchart TD
  A["src/*.yaml"] --> B["bin/yaml-to-test"]
  B --> C["bin/suite-to-data"]
  B --> D["bin/suite-to-testml"]
  C --> E["bin/run-all-parsers"]
  F["Makefile"] --> C
```

## Essayer
```bash
git clone https://github.com/yaml/yaml-test-suite -b data-YYYY-MM-DD
make data
make data-update
make testml
```

## Coût et pièges
Gratuit, licence MIT. Ne pas utiliser la branche `data` directement : elle contient des commits non publiés et est réécrite de force. Prendre une release.

## Ce que ce n'est pas
Ce n'est pas un analyseur YAML : c'est un jeu de tests pour en valider un.

## Alternatives
Aucune alternative nommée.

## Pour toi
Surveiller : utile si tu écris ou audites un outil qui lit du YAML (configs MLOps), sans besoin immédiat.

