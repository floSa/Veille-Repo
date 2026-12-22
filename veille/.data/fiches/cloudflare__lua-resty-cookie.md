---
schema: 1
depot: cloudflare/lua-resty-cookie
source_readme_sha: 4e3176529261cee6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, archivé, dernier commit ancien]
verdict: ignorer
---

# cloudflare/lua-resty-cookie

> **Bibliothèque Lua** qui lit et écrit les cookies HTTP dans Nginx avec ngx_lua.

## Le problème
Nginx ne fournit pas directement de lecture commode de l'en-tête Cookie en Lua.

## Ce que ça fait vraiment
Lit un cookie ou tous les cookies d'une requête, et mesure la taille de l'en-tête.
Écrit des en-têtes `Set-Cookie` avec domaine, chemin, expiration, SameSite, secure et httponly.
Tout tient dans `lib/resty/cookie.lua`, testé par `t/sanity.t`.

## Comment c'est branché
```mermaid
flowchart TD
  nginx["Nginx + ngx_lua"] --> lib["lib/resty/cookie.lua"]
  mk["Makefile"] --> t["t/sanity.t"]
  r1["rockspecs 0.1.0-2"] --> lib
  t --> lib
  rd["README.md"] --> lib
```

## Essayer
```bash
# dans nginx.conf, bloc http
# lua_package_path "/path/to/lua-resty-cookie/lib/?.lua;;";
# puis en Lua : local ck = require "resty.cookie"
```

## Coût et pièges
Nginx compilé avec ngx_lua. Dépôt archivé, dernier push en 2023.
Le README mentionne une licence BSD, non reconnue par le catalogue.

## Ce que ce n'est pas
Pas un gestionnaire de sessions ni de signature de cookies.
Plus de correctifs à attendre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : dépôt archivé ; à ne reprendre qu'en maintenant toi-même un Nginx avec Lua.

