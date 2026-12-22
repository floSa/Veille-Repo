---
schema: 1
depot: kleampa/not-paid
source_readme_sha: 800330a94ac88796
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# kleampa/not-paid

> **Script de représailles** qui efface progressivement le site d'un client qui n'a pas payé.

## Le problème
Un prestataire impayé cherche un moyen de pression après la livraison.

## Ce que ça fait vraiment
Un fichier JavaScript compare la date à `due_date` et `days_deadline`.
Il réduit chaque jour l'opacité du `body` jusqu'à rendre le site invisible.

## Comment c'est branché
```mermaid
flowchart TD
  HEAD["balise head"] --> JS["not-paid.js"]
  DD["due_date"] --> JS
  DL["days_deadline"] --> JS
  JS --> BODY["opacité du body"]
  README["README.md"] --> JS
```

## Essayer
Aucune commande documentée : charger `not-paid.js` dans le `head` de la page.
```javascript
var due_date = new Date('2017-02-27');
var days_deadline = 60;
```

## Coût et pièges
Saboter un site livré peut engager ta responsabilité juridique, même avec un impayé.
Le script se voit et se retire en quelques secondes.

## Ce que ce n'est pas
Pas un moyen de recouvrement.
Les contributions sont refusées.

## Alternatives
Aucun dépôt alternatif nommé ; le README cite seulement des portages.

## Pour toi
Ignorer : c'est un sabotage caché dans un livrable, à ne jamais mettre en production.

