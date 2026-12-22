---
schema: 1
depot: apache/iceberg-rust
source_readme_sha: f9b07cd81e79f482
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/iceberg-rust

> **Implémentation Rust** d'Apache Iceberg, pour lire et écrire des tables depuis un programme natif.

## Le problème
Le format de table Iceberg était surtout accessible via des moteurs JVM.
Un service en Rust avait besoin d'une bibliothèque native pour y accéder.

## Ce que ça fait vraiment
La crate `iceberg` implémente le format de table ; d'autres crates ajoutent les catalogues REST, Glue, HMS, SQL et S3 Tables.
Des crates séparées gèrent le stockage via OpenDAL et un cache Moka, et des liaisons Python existent.
Databend, RisingWave, Lakekeeper ou Spice.ai figurent parmi ses utilisateurs.

## Comment c'est branché
```mermaid
flowchart TD
  core["crates/iceberg"] --> cat["crates/catalog"]
  core --> sto["crates/storage"]
  ex["crates/examples"] --> core
  py["bindings/python"] --> core
  dev["dev/ docker-compose"] --> cat
```

## Essayer
Aucune commande documentée dans le README ; les crates sont publiées sur crates.io.

## Coût et pièges
Gratuit ; il faut la chaîne Rust et, selon le catalogue, un service externe (Glue, HMS, REST) avec sa facture.
La couverture fonctionnelle est partielle : consulter la page d'état avant de compter sur une fonction. 442 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un moteur de requêtes ni un catalogue serveur.
Ce n'est pas l'implémentation Java de référence, et le README ne promet pas la parité.

## Alternatives
- Lakekeeper : un catalogue REST Iceberg, si tu cherches le serveur plutôt que la bibliothèque.

## Pour toi
À suivre de près en ingénierie de données, car il ouvre Iceberg aux services Rust et Python sans JVM, mais vérifie les fonctions requises.

