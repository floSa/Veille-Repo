---
schema: 1
depot: apache/fory
source_readme_sha: 18153c64c5926518
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/fory

> **Bibliothèque de sérialisation binaire multi-langage** pour échanger des objets entre services.

## Le problème
Échanger des objets entre Java, Python ou Go impose des schémas lourds, et `pickle` reste propre à Python.

## Ce que ça fait vraiment
Sérialise directement dataclasses, classes Java et structs Go ou Rust, références partagées et cycles compris.
Modes natif, interlangage et format en lignes pour lire un champ sans tout reconstruire.
Un compilateur de schémas `.fdl` génère les objets natifs.

## Comment c'est branché
```mermaid
flowchart TD
  EX["fichiers .fdl"] --> CO["fory_compiler"]
  CO --> J["java/fory-core"]
  CO --> P["python/pyfory"]
  CO --> R["rust/fory-core"]
  J --> JF["java/fory-format"]
  IT["integration_tests"] --> P
```

## Essayer
```bash
pip install pyfory
pip install "pyfory[format]"
pip install fory-compiler
foryc tree.fdl --lang java,python,rust --output ./generated
```

## Coût et pièges
Gratuit. Pour des données non fiables, garder l'enregistrement des types activé.
Tous les pairs doivent partager identité de type, mode et schéma.

## Ce que ce n'est pas
Pas un format lisible ni un format de stockage analytique.
Les chiffres de débit viennent des bancs d'essai du projet.

## Alternatives
Aucun dépôt nommé ; le README se compare à Kryo, Hessian et pickle.

## Pour toi
À surveiller pour du passage d'objets entre Python et JVM dans un pipeline, après avoir mesuré sur tes données.

