---
schema: 1
depot: Perl/perl5
source_readme_sha: 16381bf5fe73ad96
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Perl/perl5

> Code source de l'interpréteur Perl, langage généraliste historiquement tourné vers le texte.

## Le problème
Manipuler du texte et automatiser de l'administration système dans un langage compilé est fastidieux.

## Ce que ça fait vraiment
Lit un script, le découpe, construit des opérations et les exécute.
Gère scalaires, tableaux, hachages, objets, expressions régulières, Unicode et entrées-sorties.
Charge des extensions dynamiques et s'adapte à plusieurs plateformes.

## Comment c'est branché
```mermaid
flowchart TD
  I["perl.c"] --> L["toke.c"]
  L --> P["perly.c"]
  P --> O["op.c"]
  I --> E["pp.c"]
  E --> V["sv.c"]
  E --> R["regexec.c"]
  E --> IO["perlio.c"]
```

## Essayer
```bash
./Configure -des -Dprefix=$HOME/localperl
make test
make install
perldoc perl
```

## Coût et pièges
Chaîne C nécessaire pour compiler. Double licence GPL ou Artistic au choix. Perl est souvent déjà présent sur les systèmes Unix.

## Ce que ce n'est pas
Pas CPAN : les modules tiers se distribuent à part.
Compiler depuis les sources n'est utile que pour une version précise.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : en data et IA, Python domine ; Perl ne sert que pour maintenir de l'existant.

