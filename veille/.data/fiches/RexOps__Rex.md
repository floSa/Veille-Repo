---
schema: 1
depot: RexOps/Rex
source_readme_sha: 782b00aea5e23410
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# RexOps/Rex

> Framework d'automatisation écrit en Perl pour gérer des machines locales ou distantes par SSH.

## Le problème
Les outils d'automatisation imposent un modèle et un gros déploiement initial.

## Ce que ça fait vraiment
Le code Rex est du Perl : tu écris tes tâches en Perl, en local, et il gère les machines distantes par SSH. Au choix push ou pull, impératif ou déclaratif. Extensible via CPAN, et via Inline et FFI::Platypus pour d'autres langages.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    R["Rexfile en Perl"] --> X["Rex local"]
    X --> S["SSH"]
    S --> H["Machines distantes"]
    C["Modules CPAN"] --> R
```

## Essayer
```bash
cpanm Dist::Zilla
dzil authordeps | cpanm
dzil listdeps | cpanm
dzil install
```

## Coût et pièges
Gratuit. Il faut un environnement Perl ; installation aussi via gestionnaire de paquets ou CPAN (voir le site). Le catalogue ne détecte aucune licence.

## Ce que ce n'est pas
Pas un outil à agent installé sur chaque machine. Les exemples d'usage sont sur le site, pas dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent seulement si tu connais Perl ; pour du MLOps courant, un outil plus répandu sera plus simple.

