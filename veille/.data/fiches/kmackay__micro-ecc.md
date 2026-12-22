---
schema: 1
depot: kmackay/micro-ecc
source_readme_sha: 6dc943ae31e374dc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kmackay/micro-ecc

> **Bibliothèque C** d'ECDH et ECDSA, compacte, pour microcontrôleurs 8, 32 et 64 bits.

## Le problème
Les bibliothèques de cryptographie classiques sont trop grosses pour un petit microcontrôleur.
L'allocation dynamique y est souvent indisponible.

## Ce que ça fait vraiment
`uECC.c` implémente l'échange de clés et la signature sur courbes elliptiques, derrière `uECC.h`.
Cinq courbes : secp160r1, secp192r1, secp224r1, secp256r1 et secp256k1.
Assembleur optionnel pour AVR, ARM et Thumb ; aucune allocation dynamique ; résistance annoncée aux attaques par canaux auxiliaires connues.

## Comment c'est branché
```mermaid
flowchart TD
  h["uECC.h"] --> c["uECC.c"]
  c --> curves["curve-specific.inc"]
  c --> plat["platform-specific.inc"]
  plat --> arm["asm_arm.inc"]
  plat --> avr["asm_avr.inc"]
  test["test/test_ecdsa.c"] --> h
```

## Essayer
Aucune commande documentée : on copie les fichiers uECC dans son projet et on inclut `uECC.h`, ou on passe par le gestionnaire de bibliothèques Arduino.

## Coût et pièges
Licence BSD-2-Clause, gratuit. Compilateur C avec `stdint.h` ; sur Thumb-1, `-fomit-frame-pointer` ; sur AVR, optimisations obligatoires.
Les options de compilation se passent au build de `uECC.c`, pas dans le code appelant.

## Ce que ce n'est pas
Ce n'est pas une pile TLS ni un gestionnaire de clés.
Les clés publiques non compressées sont sans le préfixe `0x04`, ce qui surprend à l'intégration.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile en embarqué, mais pour la data ou le MLOps une bibliothèque cryptographique d'usage courant suffit, donc à ignorer.

