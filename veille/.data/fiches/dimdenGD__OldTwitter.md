---
schema: 1
depot: dimdenGD/OldTwitter
source_readme_sha: a6a6cf03686d0dce
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# dimdenGD/OldTwitter

> **Extension navigateur** qui remet l'ancienne interface de Twitter à la place de l'actuelle.

## Le problème
Les utilisateurs qui préfèrent l'interface de 2015 ou 2018 n'ont plus d'option officielle.

## Ce que ça fait vraiment
Remplace la page par ses propres vues et appelle directement les API de Twitter.
Retire publicités et traçage, rétablit la chronologie inversée.
Téléchargement des médias, traduction, suivi des désabonnés, raccourcis clavier.

## Comment c'est branché
```mermaid
flowchart TD
  M["manifest.json"] --> BG["scripts/background.js"]
  M --> INJ["scripts/injection.js"]
  INJ --> API["scripts/apis.js"]
  API --> TC["scripts/tweetConstructor.js"]
  TC --> LH["layouts/home"]
  TC --> LP["layouts/profile"]
```

## Essayer
Aucune commande documentée. Installer depuis le Chrome Web Store, ou charger le dossier décompressé via `chrome://extensions`.

## Coût et pièges
Gratuit, avec un compte Twitter. Sur Firefox, l'installation manuelle disparaît à la fermeture, sauf édition Developer.

## Ce que ce n'est pas
Ce n'est pas un client officiel : un changement côté Twitter peut la casser, et les conditions d'usage sont à considérer.
La licence n'est pas identifiée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un confort de navigation et non un outil de collecte de données.

