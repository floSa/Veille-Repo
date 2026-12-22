---
schema: 1
depot: kovidgoyal/kitty
source_readme_sha: 9e49562f4e0410ab
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: surveiller
---

# kovidgoyal/kitty

> **Terminal accéléré par GPU**, multiplateforme, pour qui vit dans la ligne de commande.

## Le problème
Les terminaux classiques rendent lentement et offrent peu d'extensions.

## Ce que ça fait vraiment
D'après le code : un émulateur de terminal en C, Python et Go, rendu par shaders.
Des extensions appelées « kittens » (diff, presse-papiers) et une intégration aux shells.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.py"] --> M["main.py"]
  IN["keys.c"] --> I["input.c"]
  CH["child.c"] --> M
  M --> GL["gl.c"]
  M --> K["kittens"]
  SH["shell-integration"] --> CH
```

## Essayer
Aucune commande documentée dans le README : voir le site sw.kovidgoyal.net/kitty.

## Coût et pièges
Gratuit, sous GPL-3.0. Rendu GPU requis, à vérifier sur machine virtuelle ou distante.

## Ce que ce n'est pas
Pas un shell. Le README est très court et ne détaille ni installation ni fonctions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : un confort possible au quotidien, à tester sur ton système avant d'en changer.

