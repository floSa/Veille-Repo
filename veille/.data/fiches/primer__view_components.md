---
schema: 1
depot: primer/view_components
source_readme_sha: 5b5bf31e368961b4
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

# primer/view_components

> Composants Ruby on Rails du design system Primer de GitHub, désormais en maintenance.

## Le problème
Reproduire à la main les éléments d'interface d'un design system dans Rails crée des écarts et de la duplication.

## Ce que ça fait vraiment
Gemme Ruby de composants, formulaires et utilitaires Primer.
Aperçus et application de démo pour documenter et tester.
Un générateur Thor crée de nouveaux composants.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["app/components"] --> LIB["lib/primer"]
  FRM["app/forms"] --> CMP
  PRV["previews/primer"] --> CMP
  DEM["demo"] --> PRV
  GEN["component_generator.thor"] --> TPL["templates"]
  TPL --> CMP
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut Ruby on Rails. Depuis février 2026, seuls sécurité, dépendances et bugs critiques sont traités ; avant la 1.0, les versions correctives peuvent casser.

## Ce que ce n'est pas
Ce n'est plus un projet évolutif : GitHub conseille Primer React en interne et le fork aux autres.

## Alternatives
Aucun dépôt nommé ; le README recommande Primer React.

## Pour toi
À ignorer : bibliothèque d'interface Rails en fin de vie, sans lien avec la data ou l'IA.

