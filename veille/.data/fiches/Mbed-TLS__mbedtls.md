---
schema: 1
depot: Mbed-TLS/mbedtls
source_readme_sha: 430e0a9c9eabac81
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Mbed-TLS/mbedtls

> **Une bibliothèque C de TLS, DTLS et X.509**, compacte, pour systèmes embarqués.

## Le problème
Un appareil contraint a besoin de canaux chiffrés sans la taille d'une pile TLS de serveur.

## Ce que ça fait vraiment
Gère poignées de main TLS et DTLS, certificats, clés de session et cache.
La cryptographie vient du sous-module TF-PSA-Crypto (API PSA).
La compilation produit trois bibliothèques et se configure par fichiers d'en-tête ou `scripts/config.py`.

## Comment c'est branché
```mermaid
flowchart TD
  app["programs/ssl/ssl_client2.c"] --> tls["library/ssl_tls.c"]
  tls --> t13["ssl_tls13_client.c"]
  tls --> rec["ssl_msg.c"]
  t13 --> keys["ssl_tls13_keys.c"]
  keys --> psa["TF-PSA-Crypto"]
  rec --> net["net_sockets.c"]
  tls --> x509["x509_crt.c"]
```

## Essayer
```bash
git submodule update --init --recursive
cmake /path/to/mbedtls_source
cmake --build .
ctest
```

## Coût et pièges
Gratuit ; double licence Apache-2.0 ou GPL-2.0-ou-ultérieure selon le README. Outils requis : CMake 3.20.2, C99, et pour la branche de développement Python et Perl.

## Ce que ce n'est pas
Ce n'est pas un serveur ni un proxy TLS ; les programmes d'exemple ne sont pas prêts pour une application réelle.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile au logiciel embarqué, alors que Python couvre déjà tes besoins TLS.

