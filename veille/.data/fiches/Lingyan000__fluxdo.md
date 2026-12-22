---
schema: 1
depot: Lingyan000/fluxdo
source_readme_sha: df36239c27013149
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Lingyan000/fluxdo

> **Client Flutter non officiel** du forum Linux.do, sur mobile et bureau, en chinois.

## Le problème
Parcourir un forum depuis un navigateur mobile est peu confortable.
Le réseau peut aussi subir une pollution DNS.

## Ce que ça fait vraiment
Lecture, publication, recherche, notifications en temps réel, favoris et éditeur Markdown.
Un proxy DoH avec ECH écrit en Rust est intégré.
Android, iOS, Windows, macOS et Linux sont visés.

## Comment c'est branché
```mermaid
flowchart TD
  P["lib/pages"] --> S["lib/providers"]
  P --> M["lib/modules"]
  M --> F["Linux.do"]
  SV["lib/services"] --> N["services/network"]
  N --> D["core/doh_proxy"]
  D --> F
```

## Essayer
```bash
git clone https://github.com/Lingyan000/fluxdo.git
cd fluxdo
melos bootstrap
just sync
just run -- -d windows
```

## Coût et pièges
Compiler demande Flutter, Rust et `just`.
Il faut un compte Linux.do pour participer.

## Ce que ce n'est pas
Ce n'est pas un client officiel ni un client de forum générique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu fréquentes Linux.do : l'intérêt se limite à cette communauté.

