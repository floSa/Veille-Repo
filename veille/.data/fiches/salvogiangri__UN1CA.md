---
schema: 1
depot: salvogiangri/UN1CA
source_readme_sha: 26015834402c45e1
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# salvogiangri/UN1CA

> Système de construction d'un firmware Samsung Galaxy modifié, pour utilisateurs avancés.

## Le problème
Le firmware d'origine embarque des applications inutiles et réserve des fonctions récentes aux modèles haut de gamme.

## Ce que ça fait vraiment
Les scripts téléchargent et extraient le firmware, appliquent mods, correctifs et nettoyage, puis produisent un zip à flasher pour l'appareil cible. Le résultat intègre les fonctions Galaxy AI et aussi des contournements des contrôles d'intégrité (Play Integrity, attestation de clé).

## Comment c'est branché
```mermaid
flowchart TD
  ENV["buildenv.sh"] --> ZIP["build_flashable_zip.sh"]
  TGT["target/a53x/config.sh"] --> ZIP
  ZIP --> MOD["apply_modules.sh"]
  MOD --> MODS["unica/mods"]
  MOD --> PAT["unica/patches"]
  SEC["security"] --> ZIP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, GPL-3.0. Flasher exige de déverrouiller l'appareil, avec risque de brique et de perte de garantie. Certaines options exigent un keybox valide, et contourner l'attestation enfreint les conditions des services.

## Ce que ce n'est pas
Ce n'est pas un firmware officiel ni fini : le projet se dit en cours de développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : modification de téléphone risquée, sans lien avec la donnée.

