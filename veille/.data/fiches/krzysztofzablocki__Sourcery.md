---
schema: 1
depot: krzysztofzablocki/Sourcery
source_readme_sha: 0a5411cdf803c00b
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# krzysztofzablocki/Sourcery

> **Générateur de code Swift qui produit le code répétitif à partir de templates, pour développeurs Apple.**

## Le problème
En Swift, les mocks, l'égalité ou le hachage s'écrivent à la main pour chaque type et divergent au premier refactoring.

## Ce que ça fait vraiment
Analyse les sources avec SwiftSyntax et assemble un modèle des types.
Applique un template Stencil, Swift ou EJS, puis écrit les fichiers générés.
S'utilise en ligne de commande, avec un fichier `.sourcery.yml`, un mode `--watch`, un plugin Swift Package ou un hook pre-commit.

## Comment c'est branché
```mermaid
flowchart TD
  exe["main.swift CLI"] --> src["Sourcery.swift"]
  conf["Configuration.swift"] --> src
  src --> fps["FileParserSyntax.swift"]
  fps --> comp["Composer.swift"]
  comp --> sten["StencilTemplate.swift"]
  tmpl["AutoMockable.stencil"] --> sten
  sten --> gen["Generator.swift"]
```

## Essayer
```bash
brew install sourcery
./bin/sourcery --sources <sources path> --templates <templates path> --output <output path>
```

## Coût et pièges
Outil gratuit sous MIT ; l'éditeur Sourcery Pro est un produit à part sur le Mac App Store.
Les templates JS ne sont pas pris en charge quand on compile avec SPM.

## Ce que ce n'est pas
Pas un outil pour d'autres langages que Swift.
Pas un générateur d'accès aux ressources (.xib, .storyboards), rôle que le README confie à SwiftGen.

## Alternatives
SwiftGen : complémentaire, pour le code lié aux ressources.

## Pour toi
À ignorer pour la data ou l'IA : tout est lié à Swift, sans passerelle vers un pipeline Python.

