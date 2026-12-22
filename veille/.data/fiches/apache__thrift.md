---
schema: 1
depot: apache/thrift
source_readme_sha: e74da7737256535a
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/thrift

> **Pile RPC multi-langages** qui génère clients et serveurs depuis un fichier d'interface.

## Le problème
Faire dialoguer des services écrits dans des langages différents impose de réécrire sérialisation et transport.

## Ce que ça fait vraiment
Le compilateur C++ lit un fichier `.thrift` et génère le code.
Les bibliothèques de `lib/` gèrent transport, sérialisation et traitement, pour 28 langages annoncés.
La compatibilité entre anciennes et nouvelles versions est prévue.
Des tests croisés vérifient l'interopérabilité.

## Comment c'est branché
```mermaid
flowchart TD
  idl["tutorial.thrift"] --> comp["compiler/cpp"]
  comp --> py["lib/py"]
  comp --> java["lib/java"]
  comp --> cpp["lib/cpp"]
  comp --> go["lib/go"]
  test["test/"] --> cpp
```

## Essayer
```bash
./bootstrap.sh
./configure
make
make -k check
choco install thrift
```

## Coût et pièges
Gratuit, Apache-2.0. La construction dépend de Boost et d'outils par langage ; `make install` demande les droits administrateur.
Java, Ruby et PHP s'installent à part.

## Ce que ce n'est pas
Pas un maillage de services ni une solution d'authentification.
Pas de calendrier de publication fixe.

## Alternatives
Protocol Buffers est cité comme source d'inspiration, sans lien de dépôt.

## Pour toi
À connaître pour dialoguer avec des systèmes de données qui l'emploient déjà ; pour un projet neuf, comparer avec gRPC avant de choisir.

