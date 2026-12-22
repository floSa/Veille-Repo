---
schema: 1
depot: yaml/go-yaml
source_readme_sha: ea700336972a0e7b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# yaml/go-yaml

> Bibliothèque Go qui lit et écrit du YAML, reprise par l'organisation YAML officielle.

## Le problème
Le dépôt d'origine `go-yaml/yaml` a été déclaré non maintenu en avril 2025, alors que beaucoup de projets Go en dépendent.

## Ce que ça fait vraiment
Sérialise et désérialise entre YAML et structures Go, avec l'essentiel de YAML 1.2 et quelques comportements 1.1.
Les versions v1 à v3 ne reçoivent que des correctifs de sécurité ; le travail se fait en v4.
Une CLI `go-yaml` montre les étapes internes du traitement.

## Comment c'est branché
```mermaid
flowchart TD
  YML["yaml.go"] --> RD["reader et scanner"]
  RD --> PRS["parser.go"]
  PRS --> CMP["composer et constructor"]
  CMP --> NODE["node.go"]
  YML --> REP["representer et serializer"]
  REP --> EMT["emitter et writer"]
  CLI["cmd/go-yaml"] --> YML
```

## Essayer
```bash
go get go.yaml.in/yaml/v4
go install go.yaml.in/yaml/v4/cmd/go-yaml@latest
```

## Coût et pièges
Il faut passer au chemin d'import `go.yaml.in/yaml/v4` ; les booléens `yes` et `on` ne sont reconnus que vers un champ booléen typé.

## Ce que ce n'est pas
Ce n'est pas une conformité complète à YAML 1.2 : les octaux `0777` de la 1.1 restent le format d'écriture.

## Alternatives
- go-yaml/yaml : le dépôt d'origine, désormais non maintenu, à ne garder que pour l'existant figé.

## Pour toi
À adopter pour tout outil Go lisant des manifestes ou des configurations : c'est la suite maintenue de la bibliothèque standard de fait.

