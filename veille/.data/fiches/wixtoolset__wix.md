---
schema: 1
depot: wixtoolset/wix
source_readme_sha: 1b921b2c9f63ef3f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# wixtoolset/wix

> **Chaîne d'outils** qui compile des descriptions XML en installeurs Windows, pour développeurs.

## Le problème
Créer un installeur Windows fiable à la main est complexe.
Il faut un format déclaratif reproductible.

## Ce que ça fait vraiment
La ligne de commande `wix` compile les sources XML selon des schémas.
Elle s'appuie sur des bibliothèques communes et charge des extensions.
Ce dépôt contient le code de l'outil lui-même.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["devbuild.cmd"] --> PROPS["src/Directory.Build.props"]
  PROPS --> WIX["src/wix"]
  XSD["src/xsd"] --> WIX
  API["src/api"] --> WIX
  LIBS["src/libs"] --> API
  WIX --> EXT["src/ext"]
```

## Essayer
```bash
git clone https://github.com/yourdomain/wix.git
devbuild
build\wix\Debug\publish\wix\wix --help
```

## Coût et pièges
Des frais de maintenance sont exigés si le projet te sert à générer un revenu, y compris pour télécharger les versions. Compiler demande Windows, Visual Studio 2026 et de nombreux composants.

## Ce que ce n'est pas
Pas un outil multiplateforme ni un gestionnaire de paquets.
L'usage commercial n'est pas simplement gratuit.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data ou MLOps, car il ne sert qu'à emballer des logiciels Windows.

