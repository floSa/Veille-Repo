---
schema: 1
depot: exebetche/vlsub
source_readme_sha: 2f76378014d12988
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# exebetche/vlsub

> **Extension VLC** qui cherche et télécharge des sous-titres sur opensubtitles.org.

## Le problème
Trouver à la main un sous-titre synchronisé avec sa vidéo est fastidieux.

## Ce que ça fait vraiment
Un script Lua unique recherche par empreinte du fichier ou par nom.
Le sous-titre choisi est téléchargé à côté de la vidéo et chargé aussitôt.
L'interface est traduite par des fichiers XML, et un compte opensubtitles évite la limite de téléchargement.

## Comment c'est branché
```mermaid
flowchart TD
  lua["vlsub.lua"] --> loc["locale/*.xml"]
  lua --> search["opensubtitles.org recherche"]
  search --> dl["téléchargement sous-titres"]
  dl --> lua
  read["README.md"] --> lua
```

## Essayer
Aucune commande documentée : copier `vlsub.lua` dans le dossier `lua/extensions` de VLC, puis menu Affichage > VLSub.

## Coût et pièges
Gratuit. Ne fonctionne pas avec VLC 2.1 ; le README cite les versions 2.0 et 2.2.
Dernier push en 2023, 103 issues ouvertes, dépendance à un service externe qui a déjà changé.

## Ce que ce n'est pas
Ce n'est pas un générateur de sous-titres ni de transcription.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : script non maintenu, et pour de la transcription il te faut un modèle de reconnaissance vocale.

