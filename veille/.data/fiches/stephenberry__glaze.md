---
schema: 1
depot: stephenberry/glaze
source_readme_sha: c811a12c1b9dca27
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# stephenberry/glaze

> **Bibliothèque C++23** d'en-têtes pour sérialiser des structures en JSON, BEVE et autres formats.

## Le problème
En C++, écrire à la main le code de sérialisation de chaque structure est répétitif et source d'erreurs.
Les arbres intermédiaires coûtent en mémoire et en temps.

## Ce que ça fait vraiment
Lit et écrit directement depuis les objets, par réflexion à la compilation, sans macro pour les agrégats.
Couvre JSON, BEVE, CBOR, MessagePack, CSV, TOML, YAML, BSON et d'autres.
Fonctionne sans exceptions ni RTTI, génère des JSON Schema et lit en flux à mémoire bornée.
Un volet HTTP et websockets est en développement actif.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> L["include/glaze"]
  T1["tests/json_test"] --> L
  T2["tests/beve_test"] --> L
  FZ["fuzzing"] --> L
  BM["benchmarks"] --> L
  EX["examples"] --> L
  DOC["docs"] --> EX
```

## Essayer
```bash
# Intégration CMake (FetchContent) : GIT_REPOSITORY https://github.com/stephenberry/glaze.git
# puis target_link_libraries(... glaze::glaze). Disponible aussi via Conan, build2 et Arch.
```

## Coût et pièges
Gratuit, licence MIT, mais il faut un compilateur C++23 ; MSVC demande `/Zc:preprocessor`.
Par défaut le tampon JSON doit se terminer par un caractère nul, sinon régler `null_terminated = false`.

## Ce que ce n'est pas
Pas une bibliothèque Python ni un format de stockage.
L'API réseau est annoncée comme susceptible de changer. Les benchmarks publiés viennent du projet lui-même.

## Alternatives
- simdjson : lecture à la demande, moins à l'aise quand l'ordre des clés varie, selon le README.
- yyjson : bibliothèque JSON comparée dans les mesures du README.
- nlohmann : autre option comparée, plus lente dans ces mêmes mesures.

## Pour toi
À surveiller si tu écris du C++ d'inférence ou de service ; sinon la barrière C++23 n'apporte rien à une pile Python.

