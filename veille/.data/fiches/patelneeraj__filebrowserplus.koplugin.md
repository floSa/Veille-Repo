---
schema: 1
depot: patelneeraj/filebrowserplus.koplugin
source_readme_sha: 6e0a9ac243b12833
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# patelneeraj/filebrowserplus.koplugin

> **Plugin KOReader lançant File Browser sur liseuse pour gérer les fichiers en Wi-Fi.**

## Le problème
Transférer livres et configurations sur une liseuse impose souvent un câble.

## Ce que ça fait vraiment
Démarre le binaire File Browser depuis KOReader avec port, dossier et authentification réglables.
Permet d'envoyer, télécharger, supprimer et éditer depuis un navigateur.
Ajoute arrêt automatique, démarrage avec KOReader et remise à zéro du mot de passe.

## Comment c'est branché
```mermaid
flowchart TD
  meta["_meta.lua"] --> main["main.lua"]
  main --> fb["filebrowser ARMv7"]
  fb --> user["Navigateur Wi-Fi"]
  rd["README.md"] --> main
  lic["LICENSE AGPLv3"] --> fb
```

## Essayer
Aucune commande documentée. Copier `filebrowserplus.koplugin` dans `koreader/plugins/`.

## Coût et pièges
Mot de passe par défaut connu (`admin12345678`) à changer ; binaire ARMv7 seul.
Projet archivé, comme File Browser dont il dépend selon l'auteur.

## Ce que ce n'est pas
Pas un projet maintenu : aucun correctif, y compris de sécurité.
Pas un serveur à exposer hors du réseau local.

## Alternatives
- FileSync : gestionnaire sans fil KOReader encore développé.
- Zen-FM : autre option active citée par l'auteur.

## Pour toi
À ignorer : dépôt abandonné et sans rapport avec la donnée ; l'auteur lui-même renvoie ailleurs.

