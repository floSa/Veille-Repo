---
schema: 1
depot: Ray-lea/Argus
source_readme_sha: f86c0c465ba91f82
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# Ray-lea/Argus

> **Gestionnaire de tâches** Windows en Rust, avec historique et capteurs, pour utilisateurs exigeants.

## Le problème
Le gestionnaire de Windows ne garde qu'une minute d'historique.
Il ne montre ni température CPU ni santé des disques.

## Ce que ça fait vraiment
Liste et arbre de processus, courbes par cœur, réseau, disques (SMART) et carte graphique.
Historique de 30 jours, recherche du processus qui bloque un fichier, connexions par port.
Accès MCP en lecture seule pour un client IA local, désactivé par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  G["src-gpui"] --> V["argus-view-logic"]
  V --> A["argus-app"]
  A --> C["argus-core"]
  S["argus-service"] --> C
  A --> S
  U["argus-update-signature"] --> A
```

## Essayer
```powershell
.\start.bat
.\start.bat build
```

## Coût et pièges
Windows 10 22H2 minimum, DirectX 11. La température CPU demande un pilote noyau PawnIO.
Les versions publiées ne sont pas encore signées Authenticode.

## Ce que ce n'est pas
Pas multiplateforme ni un outil de supervision de serveurs.
Les mesures de vitesse viennent de l'auteur ; dépôt créé en octobre 2026, donc peu de recul.

## Alternatives
Aucune alternative nommée hors le gestionnaire de tâches de Windows.

## Pour toi
À surveiller : l'accès MCP peut aider à diagnostiquer un poste d'entraînement, mais le projet est très jeune.

