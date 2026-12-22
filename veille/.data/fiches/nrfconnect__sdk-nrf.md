---
schema: 1
depot: nrfconnect/sdk-nrf
source_readme_sha: 877096c4c31687ff
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# nrfconnect/sdk-nrf

> **Cœur du SDK embarqué de Nordic**, pour développer sur ses puces radio avec Zephyr.

## Le problème
Développer sur des puces radio demande piles de protocoles, pilotes et versions de composants cohérentes.

## Ce que ça fait vraiment
Regroupe sous-systèmes, bibliothèques, pilotes, exemples et applications. Sert de dépôt manifeste west qui récupère Zephyr et les modules. Configuration par Kconfig et CMake.

## Comment c'est branché
```mermaid
flowchart TD
  W["west.yml"] --> M["modules/"]
  K["Kconfig.nrf"] --> S["subsys/"]
  S --> I["include/"]
  L["lib/"] --> I
  A["applications/"] --> S
  SA["samples/"] --> S
  T["tests/"] --> D["drivers/"]
```

## Essayer
Aucune commande documentée dans le README : voir la documentation officielle de Nordic.

## Coût et pièges
Gratuit à télécharger, mais utile avec du matériel Nordic. Licence à lire avant tout produit.

## Ce que ce n'est pas
Pas un SDK générique pour tout microcontrôleur. Le README, très court, ne décrit pas l'installation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : firmware embarqué, hors du champ data et MLOps sauf projet d'IA sur puce Nordic.

