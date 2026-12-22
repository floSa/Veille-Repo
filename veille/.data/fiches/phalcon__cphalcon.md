---
schema: 1
depot: phalcon/cphalcon
source_readme_sha: fd2bcbf053dd6033
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# phalcon/cphalcon

> **Framework web PHP distribué comme extension C**, pour développeurs PHP qui veulent consommer moins.

## Le problème
Un framework écrit en PHP est rechargé et interprété par l'application, ce qui pèse sur le temps et la mémoire.
Phalcon déplace le framework dans une extension native.

## Ce que ça fait vraiment
Le code est écrit en Zephir dans `phalcon/` (Mvc, Db, Filter, Support), puis compilé en C dans `ext/phalcon`.
Un noyau C (`ext/kernel`) accompagne le code généré. Des tests unitaires, de base de données et des benchmarks valident l'extension.
Binaires disponibles pour Windows, Linux, FreeBSD et macOS.

## Comment c'est branché
```mermaid
flowchart TD
  A["phalcon/Mvc"] --> E["phalcon/Contracts"]
  B["phalcon/Db"] --> E
  E --> F["ext/phalcon code genere"]
  G["ext/kernel"] --> F
  H["ext/config.m4"] --> F
  I["tests/unit"] --> F
```

## Essayer
```bash
pie install phalcon/cphalcon
```

## Coût et pièges
Il faut PHP et le droit d'installer une extension, ce qu'un hébergement mutualisé refuse souvent.
PECL est déprécié : passer par PIE.

## Ce que ce n'est pas
Ce n'est pas un paquet Composer que l'on lit et modifie en PHP.
Contribuer au cœur demande d'apprendre Zephir.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est un choix d'architecture web PHP, sans lien avec l'entraînement ou le service de modèles.

