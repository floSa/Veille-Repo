---
schema: 1
depot: pixelfed/pixelfed-rn
source_readme_sha: b57acb04995faf56
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# pixelfed/pixelfed-rn

> **Application mobile officielle** de Pixelfed, en React Native, pour les utilisateurs du réseau décentralisé.

## Le problème
Un réseau de partage de photos fédéré a besoin d'un client mobile propre pour publier et consulter.
Sans lui, il faut passer par le navigateur.

## Ce que ça fait vraiment
Routage par fichiers dans `src/app`, avec écrans publics (connexion) et écrans authentifiés.
Les composants appellent des hooks de mutation qui passent par `src/lib/api.ts` vers l'instance Pixelfed.
`AuthProvider` fournit le jeton ; un cache gère l'état côté client.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/app/_layout.tsx"] --> H["src/state/AuthProvider.tsx"]
  A --> C["src/app/(auth)/(tabs)/index.tsx"]
  C --> E["src/components/post/FeedPost.tsx"]
  E --> J["src/hooks/mutations/useLikeMutation.ts"]
  J --> I["src/lib/api.ts"]
  H --> I
  I --> K["src/state/cache.ts"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au téléchargement de l'application.

## Coût et pièges
Un compte sur une instance Pixelfed est nécessaire.
Le README ne documente ni le build ni la configuration ; la licence AGPL-3.0 impose le partage des modifications.

## Ce que ce n'est pas
Pas le serveur Pixelfed, seulement le client mobile.
Ce n'est pas non plus un modèle de documentation : le README se limite au téléchargement et aux contacts.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : un client de réseau social n'apporte rien à un travail data ou IA, sauf pour étudier une application Expo réelle.

