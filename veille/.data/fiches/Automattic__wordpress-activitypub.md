---
schema: 1
depot: Automattic/wordpress-activitypub
source_readme_sha: 988395284e29840d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Automattic/wordpress-activitypub

> Plugin WordPress qui relie un blog au fediverse, pour le suivre et le commenter.

## Le problème
Un blog reste isolé : les lecteurs de Mastodon et consorts ne peuvent ni le suivre ni y répondre directement.

## Ce que ça fait vraiment
Diffuse les articles aux abonnés via ActivityPub et reçoit les réponses en commentaires.
Expose des contrôleurs REST ; des handlers traitent les activités entrantes.
Blocs React et écrans d'administration gèrent abonnements et réglages.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["activitypub.php"] --> INC["includes/"]
  INC --> REST["includes/rest/"]
  REST --> HAND["includes/handler/"]
  HAND --> COLL["includes/collection/"]
  SRC["src/ blocs React"] --> REST
  INTEG["integration/"] --> INC
```

## Essayer
Aucune commande documentée ; une démo est disponible dans WordPress Playground.

## Coût et pièges
Il faut un site WordPress. Le périmètre du protocole pris en charge est décrit dans `FEDERATION.md`.

## Ce que ce n'est pas
Ce n'est pas un serveur fediverse complet : il fédère un blog existant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : publication sociale pour WordPress, utile seulement si ton blog technique tourne dessus.

