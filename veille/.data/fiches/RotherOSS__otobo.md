---
schema: 1
depot: RotherOSS/otobo
source_readme_sha: da5f1b863daf8f99
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# RotherOSS/otobo

> **Système de tickets web** pour supports informatiques et services clients, fork d'OTRS.

## Le problème
Un service d'assistance sans outil perd les demandes et leur historique.

## Ce que ça fait vraiment
Gère tickets, files, portail client et base de connaissances FAQ.
Automatise des processus et s'étend avec un composant ITSM et CMDB.
Propose des services web REST et SOAP, ainsi qu'un gestionnaire de paquets.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Customer Login"] --> AJ["AJAX Layer (Core.AJAX.js)"]
  AL["Agent Login"] --> AJ
  AJ --> TB["Ticketing Backend"]
  TB --> ST[("Ticket Store")]
  AD["Agent Dashboard"] --> TS["Ticket Search"]
  TS --> TA["Ticket Actions"]
  TA --> TB
```

## Essayer
Aucune commande documentée dans le README ; voir https://doc.otobo.org/.

## Coût et pièges
Installation et exploitation d'un service complet, voir les prérequis de la documentation.
Services et hébergement géré payants chez Rother OSS ; environ 247 tickets ouverts.

## Ce que ce n'est pas
Pas un SaaS gratuit ni OTRS officiel.
La partie serveur n'a pas été analysée dans le schéma.

## Alternatives
- OTRS Community Edition : projet d'origine dont OTOBO est le fork.

## Pour toi
Surveiller : source possible de données de support à classer automatiquement, mais lourd à exploiter pour un seul usage.

