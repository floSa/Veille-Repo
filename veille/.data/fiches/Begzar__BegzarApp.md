---
schema: 1
depot: Begzar/BegzarApp
source_readme_sha: 575ee793f7df02d1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# Begzar/BegzarApp

> **Client VPN Android** avec serveurs gratuits et offre payante, pour utilisateurs surtout persanophones.

## Le problème
Accéder à un internet ouvert demande souvent une configuration technique.
Les serveurs changent et doivent être rafraîchis.

## Ce que ça fait vraiment
L'application se connecte en quelques étapes et met à jour la liste des serveurs.
Une offre Premium optionnelle finance l'infrastructure.
Depuis la version 5.5.0, le code est fermé ; les anciennes versions restent visibles et le moteur réseau est remplacé par un bouchon.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> APPD["lib/app"]
  APPD --> MODS["lib/modules"]
  MODS --> COR["lib/core"]
  MODS --> STUB["engine_stub"]
  APPD --> IOSP["ios/PacketTunnel"]
  APPD --> AND["android/app"]
```

## Essayer
Aucune commande documentée : on installe l'APK des releases.

## Coût et pièges
Gratuit avec offre Premium.
La promesse de non-collecte de données n'est pas vérifiable sur les versions récentes à code fermé.

## Ce que ce n'est pas
Ce n'est plus un logiciel libre malgré la licence MIT du dépôt.
Le code publié ne permet pas de reconstruire l'application distribuée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : on ne peut pas auditer un VPN à code fermé, et il n'a aucun usage data.

