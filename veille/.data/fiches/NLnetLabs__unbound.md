---
schema: 1
depot: NLnetLabs/unbound
source_readme_sha: 823763ca6aeb270e
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# NLnetLabs/unbound

> **Résolveur DNS** récursif, validant et à cache, pour administrateurs système et réseau.

## Le problème
Dépendre du résolveur d'un fournisseur expose tes requêtes et ne garantit pas la validation DNSSEC.

## Ce que ça fait vraiment
Résout récursivement les requêtes et met les réponses en cache.
Valide les réponses avec DNSSEC.
Peut utiliser libevent pour un grand nombre de ports sortants.
Un fichier de configuration d'exemple est fourni.

## Comment c'est branché
```mermaid
flowchart TD
  D["daemon/unbound.c"] --> W["daemon/worker.c"]
  W --> L["listen_dnsport.c"]
  W --> M["services/mesh.c"]
  M --> IT["iterator.c"]
  IT --> OUT["outside_network.c"]
  IT --> VAL["validator.c"]
  M --> CACHE["cache/dns.c"]
```

## Essayer
```bash
./configure && make && make install
```

## Coût et pièges
Gratuit, sous BSD. Il faut une chaîne C, OpenSSL et libexpat, plus flex et bison depuis les sources. La configuration se lit dans `unbound.conf(5)`.

## Ce que ce n'est pas
Ce n'est pas un serveur DNS faisant autorité pour tes zones. Ce n'est pas un bloqueur de publicités prêt à l'emploi.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu gères l'infrastructure réseau d'un cluster ; le sujet relève de l'administration système.

