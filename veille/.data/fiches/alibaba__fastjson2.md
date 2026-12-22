---
schema: 1
depot: alibaba/fastjson2
source_readme_sha: 1400b170d3930d8f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# alibaba/fastjson2

> **Bibliothèque JSON pour Java et Kotlin**, avec un format binaire, successeur de FASTJSON.

## Le problème
Sérialiser de gros volumes JSON sur la JVM coûte du temps, et la première version de FASTJSON posait des questions de sécurité liées à AutoType.

## Ce que ça fait vraiment
Lit et écrit JSON et JSONB binaire.
Extrait partiellement des champs par JSONPath (SQL:2016) et valide des JSON Schema.
Désactive AutoType par défaut.
Propose une couche de compatibilité v1 et des extensions Spring.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["core/src"] --> COMPAT["fastjson1-compatible"]
  CORE --> KT["kotlin/src"]
  CORE --> EXT["extension/src"]
  EXT --> S6["extension-spring6"]
  CORE --> BM["benchmark/src"]
```

## Essayer
Aucune commande shell documentée : ajout de la dépendance Maven ou Gradle.
```groovy
implementation 'com.alibaba.fastjson2:fastjson2:2.0.66'
```

## Coût et pièges
Gratuit, JDK requis. En migrant depuis la v1, les valeurs par défaut changent et la compatibilité n'est pas garantie à 100 %.
824 issues ouvertes.

## Ce que ce n'est pas
Pas un remplacement transparent de fastjson 1.x sans tests.
Les gains de vitesse annoncés face à Jackson ou Gson viennent de l'auteur.

## Alternatives
Aucun dépôt alternatif nommé ; le README compare à Jackson, Gson et org.json.

## Pour toi
À ignorer : utile uniquement côté services Java ; en Python data il n'a pas d'usage direct.

