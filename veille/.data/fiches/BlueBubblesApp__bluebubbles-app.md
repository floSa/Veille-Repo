---
schema: 1
depot: BlueBubblesApp/bluebubbles-app
source_readme_sha: f04fdb6b14a2beb6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# BlueBubblesApp/bluebubbles-app

> **Client multiplateforme** qui apporte iMessage sur Android, Windows, Linux et web.

## Le problème
iMessage est réservé aux appareils Apple, ce qui exclut les autres membres d'une conversation.

## Ce que ça fait vraiment
Client Flutter qui se connecte à un serveur BlueBubbles tournant sur un Mac.
Il envoie et reçoit messages, médias et réactions, avec fils de discussion et thèmes.
Une configuration optionnelle « Private API » ajoute indicateurs de frappe, effets et gestion des groupes.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app"]
  app --> svc["lib/services"]
  app --> help["lib/helpers"]
  svc --> db["lib/database"]
  db --> models["lib/models"]
```

## Essayer
Aucune commande documentée : installer le serveur sur le Mac, puis le client depuis les releases ou un magasin d'applications.

## Coût et pièges
Application gratuite, mais il faut un Mac allumé (ou une VM macOS) et un identifiant Apple actif.
Les fonctions Private API demandent une configuration supplémentaire.

## Ce que ce n'est pas
Ce n'est pas un service iMessage autonome : sans serveur sur Mac, rien ne fonctionne.
Ce n'est pas un produit Apple.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : messagerie personnelle sans lien avec la data, qui exige en plus un Mac dédié.

