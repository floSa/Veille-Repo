---
schema: 1
depot: tobi/try
source_readme_sha: fc986a79525f1100
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# tobi/try

> Script qui crée et retrouve des dossiers d'expériences datés par recherche floue.

## Le problème
Les essais s'éparpillent en `test`, `test2` et dans `/tmp`, puis se perdent.

## Ce que ça fait vraiment
Interface terminal avec recherche floue et tri par récence.
Crée des dossiers préfixés par la date, clone un dépôt ou une PR, crée des worktrees git.
Un seul fichier Ruby sans dépendance, branché au shell par `try init`.

## Comment c'est branché
```mermaid
flowchart TD
  C2["bin/try"] --> C1["try.rb"]
  C1 --> C3["lib/tui.rb"]
  C1 --> C4["lib/fuzzy.rb"]
  T1["fuzzy_test.rb"] --> C4
  T2["tui_test.rb"] --> C3
  P1["Formula et flake.nix"] --> C2
```

## Essayer
```bash
gem install try-cli
eval "$(try init)"
try redis
```

## Coût et pièges
Gratuit, MIT. Il faut Ruby ; `Ctrl-D` supprime un dossier, avec confirmation.

## Ce que ce n'est pas
Pas un gestionnaire de vrais projets, l'auteur le précise.
Pas un isolateur d'environnements.

## Alternatives
fzf est cité comme approche générale, sans dépôt donné.

## Pour toi
À surveiller : pratique si tu enchaînes les prototypes et clones de veille, installation d'une minute.

