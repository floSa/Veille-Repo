---
schema: 1
depot: drakmor/nanoDNS
source_readme_sha: 75d510e798a42f15
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# drakmor/nanoDNS

> **Proxy DNS minimal** exécuté sur console PS4 ou PS5 pour bloquer des domaines.

## Le problème
Une console contacte les serveurs du constructeur, et filtrer ces domaines demande sinon un matériel réseau externe.

## Ce que ça fait vraiment
Programme C qui écoute le port 53, répond lui-même aux domaines correspondant aux masques locaux (sauf exceptions) et transmet le reste aux résolveurs amont. Il journalise requêtes et réponses dans `/data/nanodns`.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> M["main.c"]
  CONF["nanodns.ini"] --> M
  M --> OV["section overrides"]
  M --> EXC["section exceptions"]
  M --> UP["résolveurs amont"]
  M --> LOG["nanodns.log"]
```

## Essayer
```bash
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make
make test PS5_HOST=<ps5-ip-or-hostname>
```

## Coût et pièges
Gratuit, mais il faut le SDK payload et une console capable d'exécuter des payloads, ce qui implique une console modifiée. Le journal est écrasé à chaque démarrage.

## Ce que ce n'est pas
Ce n'est pas un serveur DNS généraliste : les surcharges sont en IPv4 seulement. La configuration par défaut bloque les domaines PlayStation.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de console modifiée, sans usage en data ou MLOps.

