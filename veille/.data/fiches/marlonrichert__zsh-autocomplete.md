---
schema: 1
depot: marlonrichert/zsh-autocomplete
source_readme_sha: 12e74f325abac5f7
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# marlonrichert/zsh-autocomplete

> **Plugin Zsh** qui propose les complétions en direct pendant la frappe.

## Le problème
La complétion Zsh par défaut n'affiche rien sans appui sur Tab et se configure péniblement.

## Ce que ça fait vraiment
Liste les complétions au fil de la saisie, Tab insère la première.
Recherche d'historique sur plusieurs lignes et complétion des dossiers récents.
Configure le système de complétion et des raccourcis clavier.
Calcule les suggestions de façon asynchrone.

## Comment c'est branché
```mermaid
flowchart TD
  P["zsh-autocomplete.plugin.zsh"] --> M[".autocomplete__main"]
  M --> CI[".autocomplete__compinit"]
  M --> K[".autocomplete__key-bindings"]
  M --> W[".autocomplete__widgets"]
  W --> A[".autocomplete__async"]
  A --> U["Functions/Util"]
```

## Essayer
```bash
git clone --depth 1 -- https://github.com/marlonrichert/zsh-autocomplete.git
source /path/to/zsh-autocomplete/zsh-autocomplete.plugin.zsh
exec zsh
```

## Coût et pièges
Gratuit (MIT). Zsh 5.8 recommandé. Retirer tout appel à `compinit` du `.zshrc` ; sous Ubuntu, ajouter `skip_global_compinit=1` au `.zshenv`.

## Ce que ce n'est pas
Ce n'est pas un assistant IA ni un outil pour Bash.
D'autres plugins peuvent écraser ses raccourcis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : confort de terminal réel si tu es sur Zsh, sans enjeu pour les projets eux-mêmes.

