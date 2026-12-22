---
schema: 1
depot: emqx/quic
source_readme_sha: ebcf75dc1bc3a0b9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# emqx/quic

> **Liaison Erlang et Elixir vers msquic, pour utiliser le protocole QUIC.**

## Le problème
La BEAM ne fournit pas le transport QUIC pour les services Erlang.

## Ce que ça fait vraiment
Un NIF en C appelle msquic ; les processus Erlang reçoivent les messages de connexion et de flux.
Permet d'écouter, se connecter, ouvrir des flux et échanger des données.
TLS via quictls embarqué ou OpenSSL système.
Mise à jour à chaud limitée aux versions correctives.

## Comment c'est branché
```mermaid
flowchart TD
  qe["src/quicer.erl"] --> qc["quicer_connection.erl"]
  qc --> qs["quicer_stream.erl"]
  qe --> qn["quicer_nif.erl"]
  qn --> nif["c_src/quicer_nif.c"]
  gs["get-msquic.sh"] --> cm["CMakeLists.txt"]
  cm --> nif
```

## Essayer
```bash
make ci
QUICER_TLS_VER=auto make
make doc
```

## Coût et pièges
Besoin réel : OTP 25 ou plus, rebar3 et CMake 3.16.
Statut « Preview » ; une erreur dans un NIF peut faire tomber la machine virtuelle.

## Ce que ce n'est pas
Pas une pile HTTP/3 ni un broker.
Pas utilisable hors de l'écosystème Erlang.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf si tu fais de l'Erlang : ton stack data et Python n'en tire rien.

