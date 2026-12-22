---
schema: 1
depot: saber-notes/saber
source_readme_sha: 43ffe5f798a6ed56
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# saber-notes/saber

> **Application de notes** manuscrites multiplateforme, avec synchronisation chiffrée, pour étudiants et professionnels.

## Le problème
Les applications d'écriture manuscrite sont souvent fermées et ne disent pas ce qu'elles font des notes.

## Ce que ça fait vraiment
Écriture manuscrite sur Android, iOS, macOS, Windows et Linux, avec synchronisation.
Inverse les notes, images et PDF en mode sombre.
Surligneur sans superposition de couleur et dossiers imbriqués sans limite.
Protection par deux mots de passe, serveur officiel ou auto-hébergé.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> PAGES["lib/pages"]
  PAGES --> COMP["lib/components"]
  COMP --> DATA["lib/data"]
  COMP --> SBN["packages/sbn"]
  COMP --> ONYX["onyxsdk_pen"]
  PAT["patches F-Droid"] --> AND["android"]
```

## Essayer
Aucune commande documentée : installation et build décrits sur le wiki.

## Coût et pièges
Gratuit, sous GPL-3.0. La synchronisation demande un serveur Saber, Nextcloud ou le tien. Des traductions sont faites par machine en attendant mieux.

## Ce que ce n'est pas
Ce n'est pas un outil de reconnaissance d'écriture documenté, ni un éditeur de texte collaboratif.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data : outil personnel de prise de notes, sans API ni export documentés pour un traitement.

