---
schema: 1
depot: Tencent/rapidjson
source_readme_sha: 3887f41cbc48f20f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# Tencent/rapidjson

> **Analyseur et générateur JSON** C++ en en-têtes seuls, avec API SAX et DOM.

## Le problème
Manipuler du JSON en C++ demande une bibliothèque légère et rapide, sans dépendances lourdes.

## Ce que ça fait vraiment
`reader.h` lit un flux en SAX, `document.h` construit un DOM, `writer.h` resérialise.
Prend en charge UTF-8, 16 et 32, JSON Pointer, JSON Schema et une syntaxe relâchée.
Aucune dépendance à BOOST ni à la STL.

## Comment c'est branché
```mermaid
flowchart TD
  ST["stream.h"] --> RD["reader.h SAX"]
  RD --> DOC["document.h DOM"]
  DOC --> WR["writer.h"]
  DOC --> SCH["schema.h"]
  INT["internal dtoa strtod"] --> RD
  UT["test/unittest"] --> DOC
```

## Essayer
```bash
vcpkg install rapidjson
git submodule update --init
cmake ..
ctest -V
```

## Coût et pièges
Projet C++ : il suffit de copier `include/rapidjson`. CMake pour les tests. Licence annoncée MIT dans le README, non identifiée par GitHub.

## Ce que ce n'est pas
L'exemple du README ne gère pas les erreurs.
La dernière version mise en avant date de 2016 (v1.1), et plus de 800 issues sont ouvertes.

## Alternatives
Aucune nommée comme alternative dans le README.

## Pour toi
À surveiller : pertinent seulement si tu écris de l'inférence ou un service en C++.

