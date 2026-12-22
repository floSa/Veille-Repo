---
schema: 1
depot: FasterXML/jackson-core
source_readme_sha: a8f4b5ceff39d1e3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# FasterXML/jackson-core

> Lecture et écriture JSON en flux de jetons, socle de Jackson pour Java.

## Le problème
Charger de gros documents JSON en mémoire coûte cher et expose aux entrées abusives.

## Ce que ça fait vraiment
Fournit JsonFactory, JsonParser et JsonGenerator en mode incrémental, y compris asynchrone.
Impose des limites configurables (longueur des nombres et chaînes, profondeur).
Sert de base aux formats Smile, XML, CSV, YAML, Protobuf et CBOR.

## Comment c'est branché
```mermaid
flowchart TD
  TSF["TokenStreamFactory"] --> JF["JsonFactory"]
  JF --> U8["UTF8StreamJsonParser"]
  JF --> UG["UTF8JsonGenerator"]
  JF --> ASY["json/async"]
  U8 --> SYM["ByteQuadsCanonicalizer"]
  U8 --> IO["IOContext"]
  IO --> UT["BufferRecycler"]
```

## Essayer
Dépendance Maven du README :
```bash
# <groupId>tools.jackson.core</groupId>
# <artifactId>jackson-core</artifactId>
# <version>3.2.4</version>
```

## Coût et pièges
Java 17 pour la version 3, Java 8 pour la 2.14 et plus. Les paquets changent entre 2.x et 3.x.
La taille de document est illimitée par défaut.

## Ce que ce n'est pas
Pas le mapping objet (voir Jackson Databind).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent seulement pour des pipelines Java ; en Python, il n'apporte rien.

