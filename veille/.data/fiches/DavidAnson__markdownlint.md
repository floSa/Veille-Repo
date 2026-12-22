---
schema: 1
depot: DavidAnson/markdownlint
source_readme_sha: a3b92c1075f8b3b7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# DavidAnson/markdownlint

> **Vérificateur de style** pour fichiers Markdown, avec règles configurables, en Node.js.

## Le problème
Markdown admet plusieurs styles et certaines constructions s'affichent mal selon le moteur. Sans contrôle, une documentation devient incohérente.

## Ce que ça fait vraiment
Analyse le texte avec `micromark` (CommonMark et GFM) et signale les écarts à des règles numérotées MD001 à MD060. Configuration par objet ou fichier JSON, commentaires HTML pour désactiver localement, règles personnalisées. API asynchrone, synchrone et à promesses.

## Comment c'est branché
```mermaid
flowchart TD
  helpers["helpers/helpers.cjs"] --> lib["lib/ moteur et règles"]
  styleN["style/ presets"] --> lib
  schema["schema/"] --> dts["lib/configuration.d.ts"]
  test["test/"] --> lib
  demo["demo/"] --> lib
  docb["doc-build/build-rules.mjs"] --> doc["doc/"]
```

## Essayer
```bash
npm install markdownlint --save-dev
```

## Coût et pièges
Gratuit. Ce paquet est la bibliothèque : pour la ligne de commande, prendre un outil compagnon. Toutes les règles sont actives par défaut, ce qui produit beaucoup de bruit au départ.

## Ce que ce n'est pas
Ce n'est pas un outil en ligne de commande ni un correcteur d'orthographe ou de contenu. Les directives en ligne ne sont pas prises en charge.

## Alternatives
- DavidAnson/markdownlint-cli2 : ligne de commande du même auteur, compatible pre-commit.
- igorshubovych/markdownlint-cli : autre interface en ligne de commande.
- markdownlint/markdownlint : la version Ruby d'origine.

## Pour toi
À adopter via markdownlint-cli2 en pre-commit ou en CI : il tient propres les README et fiches d'un dépôt ML sans effort.

