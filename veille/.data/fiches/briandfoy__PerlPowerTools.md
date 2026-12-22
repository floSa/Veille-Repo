---
schema: 1
depot: briandfoy/PerlPowerTools
source_readme_sha: 03d912cb652f3b9a
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# briandfoy/PerlPowerTools

> **Des commandes Unix réécrites en Perl pur, pour les systèmes qui ne les fournissent pas.**

## Le problème
Certains systèmes n'ont pas les outils Unix habituels.
Les scripts qui comptent dessus n'y tournent alors pas.

## Ce que ça fait vraiment
Fournit chaque outil classique sous forme de script Perl dans `bin/`, installé comme module Perl.
S'installe avec un client CPAN ou par `Makefile.PL`.
Les tests de `t/` partagent `common.pl`, et `packer.pl` regroupe les scripts en un seul fichier.
Depuis la version 1.046, les archives peuvent être vérifiées par attestation GitHub.

## Comment c'est branché
```mermaid
flowchart TD
  P["packer/packer.pl"] --> CAT["bin/cat"]
  LS["bin/ls"]
  SORT["bin/sort"]
  MOD["lib/PerlPowerTools.pm"] --> MK["Makefile.PL"]
  SYM["lib/PerlPowerTools/SymbolicMode.pm"] --> CAT
  CAT --> T["t/cat/cat.t"]
  LS --> T
  SORT --> COMMON["t/lib/common.pl"]
```

## Essayer
```bash
cpan PerlPowerTools
cpanm PerlPowerTools
perldoc PerlPowerTools
```

## Coût et pièges
Gratuit, mais il faut Perl et un client CPAN. Sans `INSTALL_BASE`, les scripts vont dans ton répertoire personnel et le `PATH` est à compléter.

## Ce que ce n'est pas
Ce n'est pas un environnement Linux : le README signale lui-même que WSL et d'autres solutions sont probablement mieux maintenues.
La licence n'est pas identifiée par GitHub.

## Alternatives
Le README cite WSL et d'autres solutions, sans dépôt nommé.

## Pour toi
Sans intérêt si tu travailles sous Linux ou WSL, qui fournissent déjà ces commandes.

