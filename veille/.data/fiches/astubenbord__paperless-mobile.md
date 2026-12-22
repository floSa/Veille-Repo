---
schema: 1
depot: astubenbord/paperless-mobile
source_readme_sha: 715c20e049c7d851
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# astubenbord/paperless-mobile

> **Client mobile pour paperless-ngx**, pour numériser, classer et retrouver ses documents au téléphone.

## Le problème
Gérer paperless-ngx dans un navigateur mobile est lent et pénible.

## Ce que ça fait vraiment
Consulte, ajoute, modifie et supprime des documents, gère les étiquettes, scanne et envoie, propose une boîte de réception et une recherche filtrée. Plusieurs comptes, biométrie, mTLS et 2FA.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> R["lib/routing"]
  R --> F["lib/features"]
  F --> C["lib/core"]
  F --> API["lib/api paperless_api.dart"]
  SP["paperless-ngx-api-v9.yaml"] --> G["generate_models.sh"]
  G --> API
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut un serveur paperless-ngx, et les droits `Users -> View` et `UISettings -> View` pour chaque utilisateur. Derrière un proxy inverse, augmenter la limite d'envoi, sinon les gros fichiers échouent en silence.

## Ce que ce n'est pas
Pas un gestionnaire de documents autonome : sans serveur paperless-ngx, l'application est inutile. 135 issues ouvertes à examiner avant adoption.

## Alternatives
- L'interface web de paperless-ngx dans un navigateur mobile, citée comme plus lente.

## Pour toi
Surveiller seulement si vous hébergez déjà paperless-ngx : confort d'usage personnel, sans apport pour un pipeline.

