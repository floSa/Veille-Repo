---
schema: 1
depot: cv-cat/DouYin_Spider
source_readme_sha: 6ee4fbd4cb1ddbc2
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [version de Python, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# cv-cat/DouYin_Spider

> Collecteur Python de données Douyin (vidéos, commentaires, direct) pour analyse ou automatisation.

## Le problème
Douyin n'offre pas ici d'accès simple à ses données publiques et de direct.
Il faut reproduire à la main les requêtes du site.

## Ce que ça fait vraiment
Récupère profils, œuvres, commentaires, recherches et listes d'abonnés, puis exporte en JSON, Excel ou médias.
Écoute les salons en direct et les messages privés par WebSocket, décodés avec protobuf.
Reconstitue en Python les signatures des requêtes, et peut aussi publier, commenter et envoyer des messages.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.py"] --> DAPI["douyin_api.py"]
  DAPI --> HDR["builder/header.py"]
  HDR --> XB["xbogus_pure.py"]
  QP["quick_publish.py"] --> CAPI["douyin_creator_api.py"]
  SRV["dy_live/server.py"] --> PB["live.proto"]
```

## Essayer
```bash
pip install -r requirements.txt
python main.py
python dy_live/server.py
```

## Coût et pièges
Python 3.9 ou plus, Node.js facultatif, et le cookie complet d'un compte connecté dans `.env`.
Le contournement des contrôles du site expose au blocage du compte et heurte vraisemblablement ses conditions d'usage.

## Ce que ce n'est pas
Pas une API officielle : tout changement du site peut le casser.
Aucune licence déclarée, et la collecte de données personnelles engage ta responsabilité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : source de données fragile, sans licence et juridiquement exposée pour un usage professionnel.

