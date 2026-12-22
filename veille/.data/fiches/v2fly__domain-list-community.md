---
schema: 1
depot: v2fly/domain-list-community
source_readme_sha: fa5828bb946f2374
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# v2fly/domain-list-community

> **Listes de domaines classés pour règles de routage** V2Ray, maintenues par la communauté.

## Le problème
Écrire à la main les règles qui routent ou bloquent des milliers de domaines est intenable.

## Ce que ça fait vraiment
Chaque fichier de `data/` est une liste (domain, full, keyword, regexp, include, attributs).
`main.go` les résout, déduplique et compile en `dlc.dat`.
Les releases publient aussi une version YAML.

## Comment c'est branché
```mermaid
flowchart TD
  DATA["data/"] --> MAIN["main.go"]
  MAIN --> DLC["internal/dlc/dlc.go"]
  DLC --> DAT["dlc.dat"]
  DAT --> DUMP["cmd/datdump/main.go"]
  TEST["main_test.go"] --> MAIN
```

## Essayer
```bash
git clone https://github.com/v2fly/domain-list-community.git
cd domain-list-community
go mod download
go run ./
```

## Coût et pièges
Gratuit ; Go et git pour générer soi-même.
Le format des fichiers n'est pas copiable tel quel dans la configuration V2Ray.

## Ce que ce n'est pas
Ce n'est pas un proxy ni un bloqueur.
Le projet précise ne recommander ni blocage ni passage par proxy.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement pour configurer un proxy ; les listes de domaines classés servent rarement en data.

