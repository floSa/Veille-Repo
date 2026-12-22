---
schema: 1
depot: razvandimescu/numa
source_readme_sha: 0030aa9fcedae7dc
ecrite_le: 2026-12-22
nature: outil
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# razvandimescu/numa

> **Résolveur DNS** portable en un binaire, avec blocage publicitaire et noms de services locaux.

## Le problème
Bloquer les publicités hors de chez soi, nommer ses services de développement et chiffrer ses requêtes demandent sinon plusieurs outils.

## Ce que ça fait vraiment
Sert le DNS classique, DoT et DoH, avec cache, liste de blocage, résolution récursive avec DNSSEC ou transfert, et mode ODoH. Donne des noms `.numa` en HTTPS à des ports locaux, découvre les autres instances par mDNS et expose une API et un tableau de bord.

## Comment c'est branché
```mermaid
flowchart TD
  A["udp_listener.rs"] --> B["ctx.rs"]
  C["doh.rs et dot.rs"] --> B
  B --> D["blocklist.rs"]
  B --> E["cache.rs"]
  B --> F["recursive.rs"]
  B --> G["forward.rs"]
  H["api.rs"] --> I["service_store.rs"]
```

## Essayer
```bash
docker run -d --name numa -p 127.0.0.1:5553:53/udp -p 127.0.0.1:5553:53/tcp \
  -p 127.0.0.1:5380:5380 ghcr.io/razvandimescu/numa
dig @127.0.0.1 -p 5553 example.com
docker exec numa numa token
```

## Coût et pièges
Le port 53 exige les droits administrateur et `install` change le DNS système et ajoute une autorité de certification locale. Par défaut, le réseau peut interroger le résolveur : règle `allow_from`.

## Ce que ce n'est pas
Ni DHCP, ni grappe, ni synchronisation entre instances. L'auteur le dit récent, et l'essentiel du code hors analyseur a été rédigé avec une IA puis relu. ODoH ne cache pas la connexion qui suit.

## Alternatives
- Pi-hole : mûr, avec interface web complète.
- AdGuard Home : mûr, plus de protocoles amont chiffrés.
- Unbound : résolveur récursif éprouvé.

## Pour toi
À surveiller : les noms `.numa` en HTTPS simplifient le développement local de services, mais le DNS principal mérite un outil plus éprouvé.

