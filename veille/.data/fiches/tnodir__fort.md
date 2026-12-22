---
schema: 1
depot: tnodir/fort
source_readme_sha: b6151bf4eda51446
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# tnodir/fort

> **Pare-feu pour Windows avec son propre pilote**, pour contrôler le réseau de chaque programme.

## Le problème
Le pare-feu intégré rend difficile de voir et limiter ce que chaque programme envoie.

## Ce que ça fait vraiment
Filtre par programme avec apprentissage ou demande, règles par adresse, port et protocole.
Limites de débit, listes de blocage mises à jour, journal, statistiques et ligne de commande.

## Comment c'est branché
```mermaid
flowchart TD
  PRO["FortFirewall.pro"] --> UI["src/ui/"]
  PRO --> DRV["src/driver/"]
  UI --> DRV
  UI --> DNS["src/dns/"]
  ISS["FortFirewall.iss"] --> UI
  CAB["deploy/driver-cab/"] --> DRV
```

## Essayer
Aucune commande documentée ; installeur sur la page des releases.

## Coût et pièges
Redistribuables Visual C++ requis et HVCI (intégrité de la mémoire) à désactiver sur Windows 10+, ce qui affaiblit une protection du système.

## Ce que ce n'est pas
Pas un complément du pare-feu Windows : il est indépendant. Pas de version Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : désactiver une protection du noyau pour un confort réseau est un mauvais échange sur un poste de travail.

