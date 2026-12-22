---
schema: 1
depot: stecman/symfony-console-completion
source_readme_sha: 6638e22cd1430dd5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# stecman/symfony-console-completion

> **Complétion bash et zsh** pour les applications PHP construites avec Symfony Console.

## Le problème
Sans complétion, l'utilisateur d'une commande PHP doit retenir les noms de commandes et d'options.

## Ce que ça fait vraiment
`CompletionCommand` génère un hook shell qui rappelle l'application à chaque tabulation. Sans configuration, il complète commandes et options ; des valeurs personnalisées sont possibles.

## Comment c'est branché
```mermaid
flowchart TD
  cmd["CompletionCommand.php"] --> hook["HookFactory.php"]
  cmd --> handler["CompletionHandler.php"]
  handler --> ctx["CompletionContext.php"]
  handler --> iface["CompletionInterface.php"]
  handler --> aware["CompletionAwareInterface.php"]
```

## Essayer
```bash
composer require stecman/symfony-console-completion
source <([program] _completion --generate-hook)
```

## Coût et pièges
La version actuelle exige Symfony 6 et PHP 8 ; sinon utiliser la 0.11.0. Peu d'évolutions à attendre.

## Ce que ce n'est pas
Ce n'est plus le choix recommandé : l'auteur conseille la complétion native de Symfony Console.

## Alternatives
La complétion native de Symfony Console : à préférer selon l'auteur pour la maintenance à long terme.

## Pour toi
À ignorer : bibliothèque PHP que son auteur lui-même déconseille pour un nouveau projet.

