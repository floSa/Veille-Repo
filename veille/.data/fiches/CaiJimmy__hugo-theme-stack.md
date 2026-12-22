---
schema: 1
depot: CaiJimmy/hugo-theme-stack
source_readme_sha: f96bbbf0b50a2f60
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, matière insuffisante]
verdict: surveiller
---

# CaiJimmy/hugo-theme-stack

> **Thème Hugo** à base de cartes pour blogueurs, avec dépôt modèle de démarrage.

## Le problème
Monter un blog statique lisible demande de construire gabarits, barre latérale, commentaires et traductions. Hugo seul n'en fournit aucun.

## Ce que ça fait vraiment
Fournit des gabarits pour l'accueil et l'article, une barre latérale et un bloc de commentaires. Les réglages passent par `params.toml`, les textes traduits par `i18n`. Un dossier `demo` sert d'exemple de contenu. Documentation en anglais et en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  PA["config/_default/params.toml"] --> BA["layouts/baseof.html"]
  I18["i18n/fr.toml"] --> BA
  BA --> HO["layouts/home.html"]
  BA --> SI["layouts/single.html"]
  BA --> SB["partials/sidebar/left.html"]
  SI --> AR["partials/article/article.html"]
  AR --> CM["partials/comments/include.html"]
```

## Essayer
Aucune commande documentée dans le README. Il renvoie au modèle `CaiJimmy/hugo-theme-stack-starter`.

## Coût et pièges
Gratuit. Il faut Hugo installé (non détaillé ici). Licence GPL-3.0, et l'auteur demande de conserver la mention « Theme Stack designed by Jimmy » et le lien.

## Ce que ce n'est pas
Ce n'est pas un générateur de site : Hugo fait le rendu. Le README ne documente presque rien, tout est sur le site externe.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement si tu veux un blog technique sous Hugo ; la GPL et la mention imposée sont à accepter avant.

