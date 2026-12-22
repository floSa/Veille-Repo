---
schema: 1
depot: Predidit/KazumiRules
source_readme_sha: 84e7ac9ec8476d43
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Predidit/KazumiRules

> **Dépôt de règles** JSON qui indiquent à l'application Kazumi où chercher des vidéos d'animés.

## Le problème
Chaque site d'animés a sa propre structure de recherche et de lecture.
L'application a besoin d'une description à jour de chacun.

## Ce que ça fait vraiment
Un fichier JSON par site décrit la recherche (GET ou POST) et le parsing du lecteur.
`script/update_index.dart` régénère `index.json` et le tableau de versions du README.
`check_deprecated_rules.dart` repère les règles obsolètes.
Certaines règles filtrent des publicités dans les flux HLS.

## Comment c'est branché
```mermaid
flowchart TD
  R["AGE.json et autres règles"] --> U["script/update_index.dart"]
  C["script/check_deprecated_rules.dart"] --> R
  U --> I["index.json"]
  U --> M["README.md"]
  I --> K["Application Kazumi"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Les règles cassent quand un site change.
La légalité des contenus servis par ces sites n'est pas documentée ; à évaluer soi-même.

## Ce que ce n'est pas
Ce n'est ni un lecteur vidéo ni un hébergeur de contenus.
Sans Kazumi, ces fichiers ne servent pas à grand-chose.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : ce sont des sélecteurs de scraping pour du divertissement, sans valeur pour un travail data ou IA.

