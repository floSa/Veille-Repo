---
schema: 1
depot: openresty/openresty
source_readme_sha: 8d5071ac290823f1
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# openresty/openresty

> **Distribution de Nginx** enrichie de Lua et de modules, pour écrire des services web.

## Le problème
Ajouter de la logique à Nginx et assembler des modules compatibles est pénible.

## Ce que ça fait vraiment
Assemble le noyau Nginx, LuaJIT, des modules tiers et leurs dépendances, avec correctifs.
Permet de scripter le traitement des requêtes en Lua.
Ajoute la lecture des résolveurs depuis `resolv.conf`.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> CF["util/configure"]
  CF --> NG["patches nginx"]
  CF --> LJ["patches LuaJIT"]
  NG --> T["t/000-sanity.t"]
  DEMO["demo/Blog"] --> NG
```

## Essayer
```bash
sudo dnf install perl dos2unix mercurial
make
```

## Coût et pièges
`make` reproduit l'archive du bundle ; pour l'installer, suivre le site officiel. Licence BSD à 2 clauses annoncée, non identifiée par GitHub.

## Ce que ce n'est pas
Pas un fork sans lien avec Nginx : il en embarque le noyau.
La résolution par `resolv.conf` n'existe pas sous Windows.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : base connue pour une passerelle devant des services de modèles, utile si tu acceptes d'écrire du Lua.

