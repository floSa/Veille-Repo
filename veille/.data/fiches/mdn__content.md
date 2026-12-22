---
schema: 1
depot: mdn/content
source_readme_sha: 1a30428bc6e27ee4
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# mdn/content

> **Sources de MDN Web Docs**, la référence collaborative sur HTML, CSS, JavaScript et les API web.

## Le problème
Sans référence commune, la documentation des technologies web est dispersée et vite périmée.

## Ce que ça fait vraiment
Contient les articles de référence, un glossaire et des parcours d'apprentissage.
Des traductions sont portées par des volontaires.
Un serveur local (Fred) prévisualise le site et Rari traite le contenu.

## Comment c'est branché
```mermaid
flowchart TD
  contrib["Contributor"] --> files["files/en-us"]
  files --> gloss["glossary"]
  files --> learn["learn_web_development"]
  rari["Rari"] --> files
  fred["Fred"] --> files
  reader["Reader"] --> fred
```

## Essayer
```bash
npm i
npm start
```

## Coût et pièges
Gratuit. La lecture se fait sur developer.mozilla.org ; l'aperçu local demande Node et sert sur le port 5042.
La licence est à vérifier avant de réutiliser ou d'indexer le texte.

## Ce que ce n'est pas
Pas une bibliothèque ni un jeu de données préparé pour l'entraînement.
Cloner n'est utile que pour contribuer ou indexer.

## Alternatives
Aucune citée dans le README.

## Pour toi
Référence à consulter pour une interface de démo, et corpus possible pour un RAG d'assistant au code après vérification de la licence.

