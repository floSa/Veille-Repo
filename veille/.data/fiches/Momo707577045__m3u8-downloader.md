---
schema: 1
depot: Momo707577045/m3u8-downloader
source_readme_sha: 925aee3e8ee2e7d7
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Momo707577045/m3u8-downloader

> **Une page web qui télécharge des vidéos m3u8**, fragment par fragment, directement dans le navigateur.

## Le problème
Une vidéo en flux HLS est découpée en de nombreux fragments `.ts` qu'un simple lien ne permet pas d'enregistrer.

## Ce que ça fait vraiment
Lit le `.m3u8`, télécharge les fragments par dix en parallèle et les assemble en un fichier.
Permet de relancer les fragments en échec, déchiffre l'AES standard et convertit en MP4.
Un script Tampermonkey injecte l'outil dans la page vidéo pour contourner les restrictions CORS.

## Comment c'est branché
```mermaid
flowchart TD
  user["m3u8-downloader.user.js"] --> idx["index.html"]
  idx --> vue["vue.js"]
  idx --> aes["aes-decryptor.js"]
  idx --> mux["mux-mp4.js"]
  idx --> ss["StreamSaver.js"]
  ss --> sw["serviceWorker.js"]
```

## Essayer
Aucune commande : ouvrir la page de l'outil (Chrome conseillé), coller le lien m3u8 trouvé dans l'onglet réseau.

## Coût et pièges
Gratuit, sans licence déclarée. Les chiffrements propres aux grandes plateformes ne sont pas gérés.
Coller du code dans la console d'un site est un risque, et télécharger peut enfreindre le droit d'auteur.

## Ce que ce n'est pas
Ce n'est pas un contournement de DRM ni un outil en ligne de commande.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : sans licence, et peu adapté à une collecte de données automatisée et traçable.

