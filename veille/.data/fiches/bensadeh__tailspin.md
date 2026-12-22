---
schema: 1
depot: bensadeh/tailspin
source_readme_sha: 16372f4475159704
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# bensadeh/tailspin

> **Colorateur de fichiers de logs en terminal, sans configuration, pour qui lit des journaux.**

## Le problème
Un log brut noie les dates, les niveaux de gravité, les adresses IP et les identifiants dans un texte uniforme.

## Ce que ça fait vraiment
Lit un fichier, l'entrée standard ou la sortie d'une commande, ligne par ligne.
Repère dates, nombres, IP, URL, UUID et mots-clés sans supposer de format, et les colore.
Affiche dans `less` ou sur la sortie standard ; thème et expressions régulières personnalisables en TOML.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.rs"] --> cli["cli/mod.rs"]
  cli --> file["file_reader.rs"]
  file --> batch["line_batcher.rs"]
  batch --> hl["highlighter.rs"]
  hl --> finders["finders"]
  finders --> merge["merge.rs"]
  merge --> render["render.rs"]
  render --> pager["pager.rs"]
```

## Essayer
```bash
brew install tailspin
cargo install tailspin
tspin application.log
kubectl logs [pod_name] --follow | tspin
tspin --exec='kubectl logs -f pod_name'
```

## Coût et pièges
Gratuit, licence MIT. Le binaire s'appelle `tspin`, pas `tailspin`.
En compilant depuis les sources, il faut une version récente de `less`.

## Ce que ce n'est pas
Pas un collecteur ni un moteur de recherche de logs : il ne stocke et n'agrège rien.
Il colore ; le filtrage passe par `less`.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter : suivre un entraînement ou des pods avec `kubectl logs` devient plus lisible pour un coût d'installation quasi nul.

