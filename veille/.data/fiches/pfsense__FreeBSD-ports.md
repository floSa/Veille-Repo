---
schema: 1
depot: pfsense/FreeBSD-ports
source_readme_sha: ae11a628ebfe4ac1
ecrite_le: 2026-12-22
nature: liste
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# pfsense/FreeBSD-ports

> **Collection de ports FreeBSD adaptée par pfSense, avec ses paquets d'extension.**

## Le problème
Compiler des logiciels tiers pour FreeBSD et pfSense demande des recettes et correctifs maintenus.
Les paquets pfSense doivent rester cohérents avec l'arbre de ports.

## Ce que ça fait vraiment
Chaque port décrit comment télécharger, compiler et empaqueter un logiciel.
Le `Makefile` racine parcourt les catégories.
S'y ajoutent des paquets pfSense comme pfBlockerNG, ACME et System Patches.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> NET["net/"]
  MK --> SEC["security/"]
  MK --> SYS["sysutils/"]
  NET --> PFB["pfSense-pkg-pfBlockerNG"]
  SEC --> ACME["pfSense-pkg-acme"]
  SYS --> PATCH["pfSense-pkg-System_Patches"]
```

## Essayer
```bash
make search name="gtk*"
make clean
```

## Coût et pièges
L'arbre grossit beaucoup à l'usage (`distfiles`, dossiers de travail) ; nettoyer après construction.
La licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Pas le code de pfSense lui-même, et pas un dépôt de paquets binaires.
Le README est celui des ports FreeBSD et ne documente pas les ajouts pfSense.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est de l'administration de pare-feu FreeBSD, hors de ton champ data et IA.

