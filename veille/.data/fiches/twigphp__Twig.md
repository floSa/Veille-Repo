---
schema: 1
depot: twigphp/Twig
source_readme_sha: 11ebe57199823e25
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

# twigphp/Twig

> **Langage de gabarits pour PHP, à la syntaxe proche de Django et Jinja.**

## Le problème
Mêler PHP et HTML rend les vues illisibles et expose aux oublis d'échappement.

## Ce que ça fait vraiment
D'après le code, un chargeur lit le gabarit, le lexer le découpe, le parser construit un arbre, et le compilateur produit du PHP mis en cache puis exécuté. Des extensions ajoutent filtres et fonctions, et un bac à sable encadre les gabarits non fiables.

## Comment c'est branché
```mermaid
flowchart TD
  env["Environment.php"] --> loader["FilesystemLoader"]
  loader --> lexer["Lexer.php"]
  lexer --> parser["Parser.php"]
  parser --> compiler["Compiler.php"]
  compiler --> cache["src/Cache"]
  cache --> tpl["Template.php"]
  ext["src/Extension"] --> env
```

## Essayer
Aucune commande documentée dans le README : voir https://twig.symfony.com/documentation .

## Coût et pièges
Gratuit, licence BSD-3-Clause. Besoin d'un environnement PHP.

## Ce que ce n'est pas
Pas un framework web ni un outil utilisable hors de PHP.

## Alternatives
- Jinja : l'équivalent Python qui a inspiré la syntaxe.
- Django : ses gabarits sont l'autre source d'inspiration citée.

## Pour toi
À ignorer : ta pile est en Python, où Jinja joue déjà ce rôle.

