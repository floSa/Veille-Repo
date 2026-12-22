---
schema: 1
depot: libexpat/libexpat
source_readme_sha: 9050593533f6aa6d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# libexpat/libexpat

> **Analyseur XML en flux** écrit en C, à intégrer dans d'autres programmes.

## Le problème
Lire de gros documents XML en entier en mémoire est coûteux pour un programme C.

## Ce que ça fait vraiment
Le README racine renvoie seulement à `expat/README.md`.
D'après le code, `xmlparse.c` analyse le flux avec tokenisation et rôles DTD, derrière `expat.h`.
Le hachage avec entropie limite les attaques par collisions ; `xmlwf`, tests et fuzzers utilisent la même API.

## Comment c'est branché
```mermaid
flowchart TD
  api["expat.h"] --> parse["xmlparse.c"]
  parse --> tok["xmltok.c"]
  parse --> role["xmlrole.c"]
  parse --> sip["siphash.h"]
  wf["xmlwf.c"] --> api
  fuzz["xml_parse_fuzzer.c"] --> api
```

## Essayer
Aucune commande documentée dans le README racine.

## Coût et pièges
Gratuit, licence MIT. Compilation par CMake ou configure.
Comme tout analyseur XML, à tenir à jour pour les correctifs de sécurité.

## Ce que ce n'est pas
Ce n'est pas un analyseur DOM : il travaille en flux avec des rappels.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer en direct : tu l'utilises déjà indirectement, par exemple via le module expat de Python, sans rien à installer.

