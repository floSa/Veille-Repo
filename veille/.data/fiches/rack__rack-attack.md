---
schema: 1
depot: rack/rack-attack
source_readme_sha: bceb75155fa7379e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# rack/rack-attack

> **Middleware Rack** qui bloque et limite les requêtes abusives, pour applications Rails et Ruby.

## Le problème
Robots, forçage de mots de passe et scrapers mal écrits dégradent la sécurité et la disponibilité d'une application web.

## Ce que ça fait vraiment
Compare chaque requête à des règles : listes d'autorisation, de blocage, limites de débit, pistages. Fail2Ban et Allow2Ban bannissent les clients fautifs. Les compteurs vont dans un cache (Redis, Memcached ou `Rails.cache`). Réponses et événements personnalisables.

## Comment c'est branché
```mermaid
flowchart TD
  attack["lib/rack/attack.rb"] --> conf["configuration.rb"]
  conf --> safe["safelist.rb"]
  conf --> block["blocklist.rb"]
  conf --> thr["throttle.rb"]
  thr --> cache["cache.rb"]
  cache --> proxy["store_proxy/"]
```

## Essayer
```bash
bundle
gem install rack-attack
```

## Coût et pièges
Gratuit ; Ruby requis. Aucune règle par défaut. Un cache en mémoire est quasi inefficace avec plusieurs processus ; préférer une base dédiée.

## Ce que ce n'est pas
Pas un pare-feu réseau : il complète `iptables` et la limitation de nginx. Il ne peut pas bloquer tous les abus.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer sauf application Ruby : tes API de modèles sont en général en Python, où le principe se réutilise mais pas le code.

