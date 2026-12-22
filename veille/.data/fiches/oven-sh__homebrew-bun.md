---
schema: 1
depot: oven-sh/homebrew-bun
source_readme_sha: f65ae981dc7da685
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# oven-sh/homebrew-bun

> **Tap Homebrew officiel pour installer Bun sur macOS et Linux.**

## Le problème
Installer et épingler une version précise de Bun avec Homebrew.

## Ce que ça fait vraiment
Fournit une formule courante et une formule par version publiée.
`release.rb` en génère une nouvelle à chaque publication.

## Comment c'est branché
```mermaid
flowchart TD
  R["scripts/release.rb"] --> C["Formula/bun.rb"]
  R --> V["Formula/bun@1.5.0.rb"]
  T["brew tap oven-sh/bun"] --> C
  T --> V
  D["README.md"] --> T
```

## Essayer
```bash
brew tap oven-sh/bun
brew install bun
brew install bun@1.5.0
brew upgrade bun
```

## Coût et pièges
Gratuit (MIT). Exige Homebrew.
`bun upgrade` fonctionne aussi, mais `brew upgrade` est recommandé.

## Ce que ce n'est pas
Pas Bun lui-même, seulement ses recettes d'installation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer comme dépôt à suivre : à utiliser seulement pour installer Bun sur ta machine.

