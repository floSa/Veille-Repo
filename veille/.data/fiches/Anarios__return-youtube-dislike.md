---
schema: 1
depot: Anarios/return-youtube-dislike
source_readme_sha: 23556f25f7402a30
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# Anarios/return-youtube-dislike

> **Extension navigateur qui réaffiche un compteur de dislikes YouTube, en partie estimé.**

## Le problème
YouTube a retiré le compteur public de dislikes, ce qui prive d'un indice de qualité avant visionnage.

## Ce que ça fait vraiment
Le content script lit la page, demande les votes à l'API du projet et dessine barre et boutons. Les chiffres combinent des données collectées avant le retrait et des extrapolations issues des utilisateurs de l'extension. Disponible pour Chrome, Firefox et en userscript.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["manifest-chrome.json"] --> CS["ryd.content-script.js"]
  MAN --> BG["ryd.background.js"]
  CS --> BAR["bar.js"]
  CS --> BTN["buttons.js"]
  BG --> V["vote-client.js"]
  US["userscript-entry.js"] --> V
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
L'API publique est limitée à 100 requêtes par minute et 10 000 par jour, avec attribution obligatoire.

## Ce que ce n'est pas
Pas le vrai compteur de YouTube : ce sont des estimations. L'extension alimente aussi le service avec les données d'usage.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Confort de navigation sans portée technique ; l'API pourrait servir à une analyse, mais les valeurs estimées biaisent tout résultat.

