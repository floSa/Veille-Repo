---
schema: 1
depot: NihilDigit/piko
source_readme_sha: 3680537658c32fdf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# NihilDigit/piko

> **Client multiplateforme** non officiel pour le stockage en ligne PikPak.

## Le problème
Parcourir et trier de gros volumes de fichiers sur ce cloud est malcommode avec les outils existants.

## Ce que ça fait vraiment
Navigation à onglets et en galerie, analyse de liens magnet et de partages, parcours d'archives sans extraction, découpe vidéo, renommage en lot, recherche de doublons et transferts multiconnexions. Les builds portent une attestation SLSA niveau 3.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src Android"] --> B["ui/src"]
  C["desktopApp/src"] --> B
  B --> D["ui-drive/src"]
  B --> E["ui-player/src"]
  D --> F["ui-core/src"]
  F --> G["shared/src"]
  H["cli/src"] --> G
```

## Essayer
Aucune commande documentée : paquets dans les releases.

## Coût et pièges
Compte PikPak obligatoire, dont les offres payantes ne sont pas détaillées ici. macOS, Linux et iOS sont expérimentaux ; l'IPA n'est pas signée.

## Ce que ce n'est pas
Pas un service de stockage ni le client officiel. Dépôt très récent (septembre 2026), interfaces susceptibles de changer.

## Alternatives
Aucune comparaison : 52funny/pikpakcli est cité comme source d'inspiration.

## Pour toi
À ignorer : lié à un seul fournisseur cloud grand public, sans usage data.

