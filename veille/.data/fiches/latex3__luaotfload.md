---
schema: 1
depot: latex3/luaotfload
source_readme_sha: ae7bd38f9973323d
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# latex3/luaotfload

> Chargeur de polices OpenType pour LuaTeX, adapté de ConTeXt, pour utilisateurs de LuaLaTeX.

## Le problème
LuaTeX ne charge pas de lui-même les polices OpenType par leur nom et leurs fonctionnalités.

## Ce que ça fait vraiment
Charge des polices OpenType avec une syntaxe de requête étendue, compatible XeTeX. Indexe les métadonnées dans une base pour charger les polices par leur vrai nom. `luaotfload.sty` démarre `main.lua`, qui consulte la base, résout les noms, charge via le fontloader de ConTeXt et peut passer par HarfBuzz. Chargé par défaut dans LuaLaTeX.

## Comment c'est branché

```mermaid
flowchart TD
  A["luaotfload.sty"] --> B["luaotfload-main.lua"]
  B --> C["luaotfload-database.lua"]
  B --> D["luaotfload-resolvers.lua"]
  D --> E["luaotfload-loaders.lua"]
  E --> F["fontloader-reference.lua"]
  E --> G["luaotfload-harf-plug.lua"]
```

## Essayer
```bash
l3build install
```

## Coût et pièges
Gratuit. Demande luatex 1.10 minimum (TeX Live 2019), luahbtex 1.11.2 pour HarfBuzz. Les autres variantes du moteur ne sont pas supportées. Licence GPL v2 citée dans le texte, non identifiée par GitHub.

## Ce que ce n'est pas
Pas un paquet de polices ni une interface haut niveau : pour cela, le README cite fontspec.

## Alternatives
- fontspec : interface de plus haut niveau, citée dans le README.

## Pour toi
Ignorer : typographie LaTeX, sans lien avec la data ou l'IA, sauf si tu produis des rapports en LuaLaTeX.

