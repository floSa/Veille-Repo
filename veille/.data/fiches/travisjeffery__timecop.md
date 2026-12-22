---
schema: 1
depot: travisjeffery/timecop
source_readme_sha: d0e176e8bbf2bca0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# travisjeffery/timecop

> Bibliothèque Ruby qui fige ou déplace l'heure dans les tests.

## Le problème
Le code qui dépend de la date est difficile à tester de façon reproductible.

## Ce que ça fait vraiment
Simule `Time.now`, `Date.today`, `DateTime.now` et, en option, `Process.clock_gettime`.
Permet de figer, voyager ou accélérer le temps, avec blocs imbriqués.
Un mode sûr impose la syntaxe à bloc pour restaurer l'heure.

## Comment c'est branché
```mermaid
flowchart TD
  TC["lib/timecop.rb"] --> CORE["timecop/timecop.rb"]
  TC --> EXT["time_extensions.rb"]
  CORE --> STK["time_stack_item.rb"]
  TT["timecop_test.rb"] --> CORE
  TAS["active_support_test.rb"] --> EXT
```

## Essayer
```bash
bundle add timecop
```

## Coût et pièges
Gratuit, sans dépendance ; le besoin réel est un projet Ruby.
Ne pas mélanger `Date.today` de Ruby et les méthodes de date de Rails.

## Ce que ce n'est pas
Ne modifie pas l'horloge du système ni des bases de données.
Sans appel à `Timecop.return`, l'heure simulée reste active.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réservé à Ruby, alors que la pile data et IA est surtout Python.

