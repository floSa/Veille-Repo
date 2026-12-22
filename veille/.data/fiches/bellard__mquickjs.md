---
schema: 1
depot: bellard/mquickjs
source_readme_sha: 389445d812580eaf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# bellard/mquickjs

> **Moteur JavaScript minuscule** pour systèmes embarqués, avec un sous-ensemble strict d'ES5.

## Le problème
Les moteurs JavaScript ordinaires demandent trop de mémoire pour un microcontrôleur.

## Ce que ça fait vraiment
Compile et exécute du JavaScript avec 10 kB de RAM et environ 100 kB de ROM. N'alloue que dans un tampon fourni, avec ramasse-miettes compactant. Produit du bytecode exécutable depuis la ROM. REPL `mqjs` avec limite de mémoire.

## Comment c'est branché
```mermaid
flowchart TD
  MJ["mqjs.c REPL"] --> MQ["mquickjs.c"]
  BD["mquickjs_build.c"] --> ST["mqjs_stdlib.c"]
  ST --> MJ
  MQ --> CU["cutils.c et dtoa.c"]
  MQ --> LM["libm.c"]
  TM["tests/mandelbrot.js"] --> MJ
```

## Essayer
```bash
make test
./mqjs --memory-limit 10k tests/mandelbrot.js
./mqjs -o mandelbrot.bin tests/mandelbrot.js
./mqjs -b mandelbrot.bin
```

## Coût et pièges
Gratuit. Le bytecode n'est pas vérifié : n'exécuter que du code de confiance. Côté C, les objets bougent, il faut des références protégées.

## Ce que ce n'est pas
Ce n'est pas QuickJS complet : pas de modules Node, tableaux sans trous, `Date.now` seul pour les dates.

## Alternatives
- bellard/quickjs : le moteur complet dont il dérive, pour le reste du langage.

## Pour toi
Curiosité intéressante pour isoler de petits scripts avec mémoire bornée, loin de ton quotidien data.

