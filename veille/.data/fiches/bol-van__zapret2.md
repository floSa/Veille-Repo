---
schema: 1
depot: bol-van/zapret2
source_readme_sha: 588a67b82141a857
ecrite_le: 2026-12-23
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# bol-van/zapret2

> **Manipulateur de paquets** programmable en Lua contre le DPI, pour routeurs et initiés réseau.

## Le problème
Le filtrage par inspection de paquets bloque ou ralentit des sites, et les parades figées cessent vite de fonctionner.
Modifier une stratégie de l'ancien zapret demandait d'écrire du C.

## Ce que ça fait vraiment
Le moteur C (nfqws2, winws2 sous Windows) intercepte les paquets, reconnaît le protocole et le type de contenu, puis les passe à des fonctions Lua.
Chaque fonction peut laisser passer, modifier, découper ou supprimer le paquet ; les verdicts se cumulent.
Des profils filtrent par port, protocole, liste d'hôtes et plage de paquets.
Cible surtout OpenWrt ; Linux, FreeBSD, OpenBSD et Windows aussi, pas macOS.

## Comment c'est branché
```mermaid
flowchart TD
  H["ipset/ listes d'hôtes"] --> F["nfq2/filter.c"]
  N["nfq2/nfqws.c"] --> F
  F --> D["nfq2/desync.c"]
  D --> L["nfq2/lua.c"]
  L --> LIB["lua/zapret-lib.lua"]
  LIB --> A["lua/zapret-antidpi.lua"]
  A --> B["files/fake"]
```

## Essayer
```bash
nfqws2 --qnum=200 --debug --lua-init=@zapret-lib.lua --lua-init=@zapret-antidpi.lua \
  --filter-tcp=80,443 --filter-l7=tls,http \
  --payload=tls_client_hello --lua-desync=fake:blob=fake_default_tls:tcp_md5:tls_mod=rnd,rndsni,dupsid \
  --payload=http_req --lua-desync=fake:blob=fake_default_http:tcp_md5
```
Suppose des règles nftables qui envoient le trafic dans la file 200.

## Coût et pièges
Gratuit, droits root nécessaires et connaissances en réseau exigées ; la documentation est surtout en russe.
Aucune licence déclarée. Le passage par Lua coûte du CPU si les filtres d'interception sont trop larges.

## Ce que ce n'est pas
Pas une solution clé en main : l'auteur dit qu'elle n'est pas destinée aux débutants.
Pas un VPN ni un service distant. La légalité du contournement dépend du pays.

## Alternatives
- bol-van/zapret : la version précédente, à stratégies fixées dans le code C.

## Pour toi
À ignorer pour un profil data ou MLOps : outil de manipulation réseau bas niveau, sans licence et sans lien avec ton métier.

