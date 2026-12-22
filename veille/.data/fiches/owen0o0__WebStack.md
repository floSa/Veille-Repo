---
schema: 1
depot: owen0o0/WebStack
source_readme_sha: e2091c5639ed4baf
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# owen0o0/WebStack

> **Thème WordPress** affichant un annuaire de sites en cartes, pour créer un portail de liens.

## Le problème
Publier une page d'adresses classées sans développer son propre site.

## Ce que ça fait vraiment
Ajoute un type de contenu « site web » dans l'administration WordPress, avec des catégories sur deux niveaux.
Les favicons sont récupérées automatiquement et les menus acceptent des icônes FontAwesome.
La mise à jour se fait en remplaçant les fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  FN["functions.php"] --> INC["inc/inc.php"]
  INC --> PT["post-type.php"]
  INC --> AJX["ajax.php"]
  INC --> FRM["cs-framework.php"]
  IDX["index.php"] --> HDR["header.php"]
  IDX --> CARD["site-card.php"]
  IDX --> FTR["footer.php"]
```

## Essayer
Aucune commande documentée : installer WordPress 4.4 ou plus, configurer la réécriture d'URL, puis téléverser et activer le thème.

## Coût et pièges
Gratuit, mais il faut héberger WordPress avec PHP 5.7 ou 7 et réécriture d'URL.
En cas d'erreur 404, réenregistrer les permaliens. Les « Webstack Pro » en circulation sont désavoués.

## Ce que ce n'est pas
Pas un site autonome ni un moteur de recherche.
Pas maintenu dans sa variante payante « Pro ».

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : un thème PHP d'annuaire n'apporte rien à un flux data, sauf besoin ponctuel d'un portail de liens.

