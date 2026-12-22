---
schema: 1
depot: McShelby/hugo-theme-relearn
source_readme_sha: 8cbe73774dd79ba6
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

# McShelby/hugo-theme-relearn

> **Thème Hugo** pour sites de documentation multilingues, utilisables même hors ligne.

## Le problème
Monter une documentation lisible avec recherche, menus et impression demande beaucoup d'intégration.

## Ce que ça fait vraiment
Fournit menu latéral, recherche, modes clair et sombre, impression et gestion de versions.
Offre des shortcodes pour Mermaid, mathématiques, OpenAPI et onglets.
Fonctionne en `file://` et sans services tiers. Dérivé du thème Learn.

## Comment c'est branché
```mermaid
flowchart TD
  C["docs/content"] --> D["layouts/_default"]
  D --> P["layouts/partials"]
  D --> S["layouts/shortcodes"]
  S --> P
  P --> I["i18n"]
  H["hugo.yaml"] --> D
```

## Essayer
Aucune commande dans le README, qui renvoie à un guide de démarrage.

## Coût et pièges
Gratuit, MIT. Demande Hugo ; la version minimale n'est pas indiquée dans le README.

## Ce que ce n'est pas
Pas un générateur de site autonome ni un wiki éditable en ligne. Il ne produit pas de documentation d'API à partir du code.

## Alternatives
- Learn : le thème d'origine dont Relearn est issu.

## Pour toi
Surveiller : candidat solide pour documenter un projet data avec Mermaid et formules, sans Python.

