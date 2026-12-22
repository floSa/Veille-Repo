---
schema: 1
depot: nextcloud/groupfolders
source_readme_sha: fb88e8710b90e93d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# nextcloud/groupfolders

> **Application Nextcloud** de dossiers partagés gérés par l'administrateur, pour groupes et équipes.

## Le problème
Des partages créés par chaque utilisateur dispersent les fichiers d'équipe et leurs droits.

## Ce que ça fait vraiment
Crée des dossiers avec quota, accessibles à des groupes, utilisateurs ou équipes.
Gère des permissions fines par fichier, avec corbeille et versions propres.
Stockage local ou objet (S3, Swift), pilotage par `occ`, API REST et WebDAV.

## Comment c'est branché
```mermaid
flowchart TD
  AS["AdminSettings.vue"] --> SA["src/services/api.ts"]
  SA --> FC["FolderController.php"]
  FC --> FM["FolderManager.php"]
  FM --> MP["MountProvider.php"]
  MP --> AM["ACLManager.php"]
  MP --> TB["TrashBackend.php"]
```

## Essayer
```bash
npm ci
npm run build
occ groupfolders:list
```

## Coût et pièges
Il faut une instance Nextcloud. Le catalogue ne déclare pas de licence, mais l'en-tête SPDX indique AGPL-3.0 ou ultérieure.
Aucun historique d'ajout des membres : tout le contenu de l'équipe est considéré comme partagé.

## Ce que ce n'est pas
Pas un outil autonome. Un « allow » l'emporte sur un « deny » entre règles avancées, ce qui peut surprendre.

## Alternatives
- Team folders : stockage lié à une équipe, géré par l'intégration d'équipes.

## Pour toi
Surveiller : utile si ton équipe héberge ses jeux de données sur Nextcloud, hors sujet sinon.

