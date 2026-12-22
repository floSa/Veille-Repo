---
schema: 1
depot: tj/commander.js
source_readme_sha: 05b962123333b68c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# tj/commander.js

> **Bibliothèque Node.js** d'analyse de ligne de commande, pour développeurs d'outils en JavaScript.

## Le problème
Lire `process.argv` à la main oblige à réécrire validation, erreurs et aide.
Les sous-commandes aggravent le tout.

## Ce que ça fait vraiment
On déclare options, arguments et sous-commandes, et la bibliothèque les analyse.
Elle refuse les options inconnues, suggère la plus proche et génère l'aide.
Gère options requises, variadiques, valeurs par défaut, hooks de cycle de vie, sous-commandes en exécutables séparés.

## Comment c'est branché
```mermaid
flowchart TD
  IX["index.js"] --> CO["lib/command.js"]
  CO --> OP["lib/option.js"]
  CO --> AR["lib/argument.js"]
  CO --> HE["lib/help.js"]
  CO --> ER["lib/error.js"]
  CO --> SS["lib/suggestSimilar.js"]
```

## Essayer
```bash
npm install commander
node split.js -s - --first a-b-c
```

## Coût et pièges
Aucun coût. Une option à valeur obligatoire avale l'argument suivant, même s'il commence par un tiret.
Les réglages ajoutés au parent après création d'une sous-commande ne sont pas hérités.

## Ce que ce n'est pas
Pas un cadre d'application ni un outil d'interface interactive.
Ne sert pas hors de Node.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : seulement utile pour une CLI en JavaScript ; en Python tu n'en as pas l'usage.

