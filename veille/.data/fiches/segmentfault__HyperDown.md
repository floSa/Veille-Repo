---
schema: 1
depot: segmentfault/HyperDown
source_readme_sha: 064fd5d9de7bd162
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# segmentfault/HyperDown

> **Un analyseur Markdown vers HTML en PHP, écrit pour le site SegmentFault.**

## Le problème
Les analyseurs PHP existants étaient jugés lents ou difficiles à maintenir par SegmentFault.
D'où une réécriture maison.

## Ce que ça fait vraiment
Convertit du Markdown en HTML via `makeHtml`, dans une classe unique `Parser.php`.
Gère titres, listes et citations imbriquées, blocs de code, tableaux, notes de bas de page.
Une interface en ligne de commande existe (`cli.php`).

## Comment c'est branché
```mermaid
flowchart TD
  CMP["composer.json"] --> P["Parser.php"]
  CLI["cli.php"] --> P
  RD["README.md exemple makeHtml"] --> P
  T["test/test.php"] --> P
```

## Essayer
Aucune commande documentée. Usage PHP : `$parser = new HyperDown\Parser; $html = $parser->makeHtml($text);`

## Coût et pièges
Demande un environnement PHP. Licence non identifiée par GitHub et dernier push de juillet 2025.

## Ce que ce n'est pas
Ce n'est pas une implémentation déclarée conforme à CommonMark.
Aucune mention d'assainissement du HTML produit : à ne pas supposer pour des entrées non fiables.

## Alternatives
Citées comme existantes, sans dépôt nommé : php-markdown, CommonMark for PHP, Parsedown.

## Pour toi
À ignorer pour un profil data ou IA, car c'est un composant PHP sans lien avec tes pipelines.

