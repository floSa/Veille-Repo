---
schema: 1
depot: oldj/SwitchHosts
source_readme_sha: 7f7c92ed4c83da69
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# oldj/SwitchHosts

> **Application de bureau** pour gérer et basculer les fichiers hosts, destinée aux développeurs.

## Le problème
Modifier le fichier hosts à la main exige des droits élevés et mène à des oublis.

## Ce que ça fait vraiment
Gère des entrées hosts système, locales, distantes, groupes et dossiers.
Bascule depuis la fenêtre ou la zone de notification, avec corbeille et import-export.
Le backend Rust écrit le fichier avec élévation ; une API HTTP locale est disponible.

## Comment c'est branché
```mermaid
flowchart TD
  UI["pages/index.tsx"] --> A["agent.ts"]
  A --> C["commands.rs"]
  C --> S["storage manifest.rs"]
  C --> H["hosts_apply write.rs"]
  H --> E["elevation.rs"]
  HT["http_api"] --> C
```

## Essayer
```powershell
choco install switchhosts
```
```bash
npm run tauri:dev
npm run tauri:build
```

## Coût et pièges
Droits administrateur pour écrire le fichier système.
L'export intégré n'inclut ni préférences ni historique : copier `~/.SwitchHosts` pour tout sauver.

## Ce que ce n'est pas
Pas un serveur DNS ni un proxy.
Il ne change la résolution que sur la machine locale.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : commode si tu jongles entre environnements de test, inutile avec un DNS géré.

