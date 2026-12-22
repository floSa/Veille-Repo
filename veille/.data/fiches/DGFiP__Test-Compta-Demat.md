---
schema: 1
depot: DGFiP/Test-Compta-Demat
source_readme_sha: 5ccb6f51996a35b7
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# DGFiP/Test-Compta-Demat

> **Contrôleur de fichiers FEC** publié par l'administration fiscale française, pour les comptabilités informatisées.

## Le problème
Un fichier d'écritures comptables non conforme à l'article A.47 A-1 du livre des procédures fiscales pose problème en contrôle.

## Ce que ça fait vraiment
Vérifie le respect des normes des fichiers d'écritures comptables. Distribué en exécutables Windows 32 et 64 bits, sources dans `src/` et documentation PDF dans `doc/`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  FEC["fichier FEC"] --> EXE["programme"]
  SRC["src/"] --> EXE
  EXE --> RES["contrôle de conformité"]
  DOC["doc/"] --> RES
```

## Essayer
Aucune commande documentée : télécharger l'exécutable depuis les releases.

## Coût et pièges
Gratuit. Le README annonce la licence CeCILL 2.1, que GitHub ne détecte pas ; dernier push en 2022, vérifier la validité face aux règles actuelles.

## Ce que ce n'est pas
Ce n'est pas un logiciel comptable : il contrôle le format, sans garantir la justesse des écritures.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf mission sur des FEC : dans ce cas ses règles de contrôle valent référence pour valider un pipeline comptable.

