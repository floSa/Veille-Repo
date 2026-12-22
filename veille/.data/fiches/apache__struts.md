---
schema: 1
depot: apache/struts
source_readme_sha: 1573c5aa829527d2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/struts

> **Framework web Java MVC** de la fondation Apache pour applications d'entreprise.

## Le problème
Mélanger accès aux données, rendu et contrôle dans les pages rend une grande application web difficile à maintenir.

## Ce que ça fait vraiment
Associe une URI à un gestionnaire de requête, puis transfère vers une ressource de réponse.
Fournit une bibliothèque de balises pour les formulaires côté serveur.
S'étend par plugins (tiles, convention, json, rest).

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> PARENT["parent/pom.xml"]
  PARENT --> BOM["bom/pom.xml"]
  BOM --> CORE["core/src/ moteur MVC"]
  CORE --> PLUG["plugins/"]
  CORE --> BOOT["boot/ Spring Boot"]
  PLUG --> SHOW["apps/showcase/"]
```

## Essayer
Aucune commande documentée dans le README ; voir le site du projet.

## Coût et pièges
Écosystème Java et Maven. Lire le guide de sécurité avant tout déploiement.
Struts 1.x ne reçoit plus de correctifs.

## Ce que ce n'est pas
Ce n'est pas un framework à composants ni un framework front-end.
Ce n'est pas fait pour démarrer un nouveau projet en Struts 1.

## Alternatives
Wicket : pour construire des composants côté serveur.
Tapestry : même approche par composants.

## Pour toi
À ignorer, car le développement web Java d'entreprise est hors de ton périmètre Python et ML.

