---
schema: 1
depot: RocketChat/Rocket.Chat
source_readme_sha: f2846b7430368be2
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# RocketChat/Rocket.Chat

> **Une messagerie d'équipe auto-hébergeable, pour les organisations soucieuses de leurs données.**

## Le problème
Les messageries hébergées placent les échanges chez un tiers.
Les environnements isolés ou réglementés ne peuvent pas les utiliser.

## Ce que ça fait vraiment
Messages en temps réel, appels vocaux, fédération, gestion des identités et chiffrement de bout en bout.
Des applications s'ajoutent via une place de marché et l'Apps-Engine.
Le client charge les messages, s'abonne aux mises à jour et tient un cache.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> CL["orchestrator.ts"]
  CL --> ROOM["MessageContentBody.tsx"]
  ROOM --> SYNC["Message Query Sync"]
  SYNC --> RT["Realtime Streams"]
  SYNC --> QC["queryClient.ts"]
  APPS["bridges.js"] --> EV["outgoingEvents.ts"]
```

## Essayer
Aucune commande serveur dans le README (voir le guide de déploiement Docker, Podman ou Kubernetes).
```bash
sudo snap install rocketchat-desktop
```

## Coût et pièges
Vérifier la configuration requise avant de déployer. Une offre cloud premium existe, et la licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Pas un simple conteneur sans entretien : une plateforme à exploiter.
Toutes les fonctions ne sont pas forcément gratuites, non précisé ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pertinent si ton organisation veut brancher des agents sur une messagerie interne souveraine, sinon trop large.

